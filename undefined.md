---
description: RAG 기반 답변 초안 생성 파이프라인, 전체 구조, 데이터흐름, 인수 후 실수를 줄이기 위한 체크리스트
---

# 안전신문고 민원 답변 자동화 시스템

***

[현재 구현 상태](undefined.md#undefined)    [아키텍처](undefined.md#undefined-2)    [범례](undefined.md#undefined-3)   [건들면 안 되는 것](undefined.md#id-1)  [자유롭게 수정 가능한 것](undefined.md#id-2)

[문제 발생 시](undefined.md#id-3)    [AI 수정 검증](undefined.md#id-4-ai)    [베포,데이터,서버](undefined.md#id-5)

***

## 현재 구현상태

{% hint style="danger" %}
아래 다이어그램은 **목표 아키텍처**다. 지금 코드에는 **답변 생성 모듈**(LLM 호출)과**테스트를 위한 임시 검색부**만 구현되어 있다.\
RDB, 벡터DB는 아직 실제로 붙어있지 않다.

검색부는 고정된 두 줄짜리 mock응답을 반환한다. 이 문서는 지금 현재 구현 상태가 이렇다\~는게 아니고 실제 연동할 때 이 규칙을 지켜라! 라고 이해해야 한다.
{% endhint %}

### 구현체 위치

* `src/llm/generate.py` (파이프라인, LLM 호출)
* `src/llm/prompts.py` (시스템 프롬프트, 출력 스키마)

두 파일 다 OpenAI 호환 인터페이스로 로컬 ollama와 외부 고사양 모델을 \
`OPENAI_BASE_URL / MODEL` 환경변수만으로 오갈 수 있게 되어 있다.

***

## 아키텍처와 데이터 플로우

민원 접수부터 답변 발송, 그리고 발송된 답변이 다시 근거자료로 들어가는 피드백 루프까지\
한 흐름으로 표시했다. 번호 (<sup>①\~⑧</sup>)은 실제 처리 순서다.

```mermaid
flowchart TD
    Start["민원인안전신문고 접수"]
    
    RDB[("RDB: 민원·답변초안·상태(<br/>received → draft → approved → sent)")]
    
    subgraph RAG_Search ["RAG 검색부"]
        SearchContract["계약: search(query, top_k) → [{content, source}, ...]"]
        VectorDB_Impl[["내부 구현: 벡터DB 종류·임베딩 모델·유사도 알고리즘·top_k 값"]]
    end

    subgraph LLM_Gen ["답변 생성 모듈"]
        GenContract["계약: OpenAI 호환 인터페이스<br/>messages + response_format(schema) →<br/>고정 JSON 필드(answer, approach, used_sources, assumptions 등)"]
        LLM_Impl[["내부 구현: base_url / model(로컬 ↔ 외부)·시스템 프롬프트 문구·temperature"]]
    end

    VectorDB[("벡터DB: 근거 코퍼스<br/>승인·발송된 답변만 임베딩")]
    
    UserAction["담당자 검토·승인·발송"]

    Start -->|"① 접수"| RDB
    
    RDB -->|"② 검색 요청 (민원 내용)"| SearchContract
    SearchContract -.-|"구현"| VectorDB_Impl
    SearchContract -->|"③ 유사 근거 검색"| VectorDB
    
    SearchContract -->|"④ 근거 + 민원 전달"| GenContract
    GenContract -.-|"구현"| LLM_Impl
    
    GenContract -->|"⑤ 답변 초안 저장 (draft)"| RDB
    
    RDB -->|"⑥ 검토 대기 노출"| UserAction
    UserAction -->|"⑦ 승인·발송 처리"| RDB
    UserAction -->|"⑧ 발송 시 임베딩 추가 (피드백 루프)"| VectorDB
    
    style Start fill:#ffe082,stroke:#ffb300,stroke-width:2px,color:#000
    style RDB fill:#e2e8f0,stroke:#64748b,stroke-width:2px,color:#000
    style VectorDB fill:#e2e8f0,stroke:#64748b,stroke-width:2px,color:#000
    style SearchContract fill:#ffcc80,stroke:#f57c00,stroke-width:2px,color:#000
    style GenContract fill:#ffcc80,stroke:#f57c00,stroke-width:2px,color:#000
    style VectorDB_Impl fill:#e0f2fe,stroke:#0284c7,stroke-width:1px,stroke-dasharray: 5 5,color:#000
    style LLM_Impl fill:#e0f2fe,stroke:#0284c7,stroke-width:1px,stroke-dasharray: 5 5,color:#000
    style UserAction fill:#ffe082,stroke:#ffb300,stroke-width:2px,color:#000
```

\[참고] ⑧번 피드백 루프: 담당자가 UI에서 발송 버튼을 누르면, RDB 상태가 `sent`로 변경됨과 동시에 해당 답변이 VectorDB로 임베딩됩니다. (draft/approved 상태에서는 절대 임베딩되지 않음)

***

## 절대 합의 없이 수정 금지한 것과 자유롭게 수정 가능 한것

인터페이스 계약(입출력 스펙)은 고정이고, 그 계약만 지키면 내부 구현은 자유롭게 바꿔도 된다.

<table><thead><tr><th width="368.4000244140625">🔶주황색 - 절대 합의 없이 수정 금지</th><th width="341.99688720703125">🟦파란색 점선 - 자유롭게 수정 가능</th></tr></thead><tbody><tr><td>인터페이스 계약. 입출력 스펙이 고정된 경계<br>이름, 필드, 타입을 바꾸면 파이프라인 전체가 깨짐</td><td>내부 구현부. 계약만 지키면 알고리즘, 모델, 문구, 파라미터를 자유롭게 바꿔도 된다.<br><br>[주의] 프롬프트 문구(prompt.py): 수정은 자유롭지만, 분량/형식 지시를 스키마로 전부 옮기면 3b 모델에서 JSON이 잘리는 현상이 발생합니다. 수정 시 반드시 ③의 장애 사례를 먼저 확인</td></tr></tbody></table>



| ⚪원통                                                 | 🟡노랑색                           |
| --------------------------------------------------- | ------------------------------- |
| 데이터 저장소 (RDB, 벡터DB). 상태 전이 규칙과 저장하는 요소의 정의가 계약에 해당함 | 자동화가 아니라 사람이 직접 개입해 판단, 승인하는 지점 |

***

### 인수인계 체크리스트

이런 상황이면 보통 이 부분이 원인이니 이 부분부터 보면 좋다\~ 이런 식으로 썼다.\
막히면 위에서부터 순서대로 체크하면 된다.

## ① 절대 건들면 안되는 부분



* [ ] `call()`의 출력 JSON 필드 구성 (`answer`, `approach`, `used_sources`, `assumptions`, baseline의 `is_info_sufficient` 등)\
  <mark style="color:$info;">필드 이름 변경, 추가, 삭제 금지.</mark> <mark style="color:$info;"></mark><mark style="color:$info;">`prompt.py`</mark><mark style="color:$info;">의 각</mark> <mark style="color:$info;"></mark><mark style="color:$info;">`*_SCHEMA`</mark><mark style="color:$info;">가 이 계약 그 자체이기 때문에</mark>

> <mark style="background-color:red;">RDB 저장 로직과 이후 화면 표시 로직이 전부 이 필드 이름을 그대로 참조한다. 여기 하나만 바뀌어도 이미 저장된 draft와 새로 생성되는 draft의 구조가 달라진다.</mark>

* [ ] `search(query, top_k)`의 입출력 형태\
  <mark style="color:$info;">입력: 문자열 쿼리, top\_k</mark>\ <mark style="color:$info;">출력:</mark> <mark style="color:$info;"></mark><mark style="color:$info;">`[{"content": ..., "source": ...}, ...]`</mark> <mark style="color:$info;"></mark><mark style="color:$info;">형태의 리스트</mark>

> <mark style="background-color:red;">지금은 mock이지만, 실제 벡터DB로 교체할 때 이 형태를 그대로 지켜야 generate.py의 나머지 코드를 한 줄도 안 건드리고 검색부만 갈아 끼울 수 있다.</mark>

* [ ] 벡터DB 임베딩 대상의 정의 (승인 후  발송된 답변만 임베딩)\
  <mark style="color:$info;">draft 상태나 반려된 답변은 절대 임베딩하지 않는다.</mark>

> <mark style="background-color:red;">가장 중요!!!!!!! 검증되지 않은 초안이 근거 코퍼스에 섞이면, 다음 생성이 그 초안을 근거로 삼고, 그 결과가 다시 임베딩 되는 식으로 품질이 스스로 나빠지는 루프가 생긴다. 되돌리려면 코퍼스에서 오염된 항목을 골라내야 하기 때문에 곤란해진다</mark>

* [ ] RDB 상태 정의 순서: `draft -> approved -> sent`\
  <mark style="color:$info;">담당자 승인 없이 draft가 바로 sent로 넘어가거나,</mark>\ <mark style="color:$info;">임베딩 트리거가 승인 이전 단계에 붙는 구조로 바꾸지 않는다.</mark>

> <mark style="background-color:red;">이 순서가 사람의 검토를 거친 것만 근거가 된다는 안전장치가 될 수 있다.</mark>\ <mark style="background-color:red;">순서를 생략하면 위 임베딩 불변식이 깨짐</mark>

* [ ] OpenAI 호환 요청 형태 자체(`message` 배열, `response_format` 파라미터명) `openai` 클라이언트 라이브러리 규격이므 로임의로 바꾸면 로컬 <-> 외부 모델 전환 스위치(`base_url`만 바뀌는 구조)가 깨진다.

> <mark style="background-color:red;">이 규격을 지키면 엔드포인트만 바꿔서 모델 교체 가능</mark>

***

## ② 자유롭게 수정 가능한 부분

위 계약만 지키면 아래는 실험적으로 수정 가능하다.

* [ ] 모델, 엔드포인트 (`MODEL`, `OPENAI_BASE_URL`, `OPENAI_API_KEY` 환경변수)\
  <mark style="color:$info;">로컬 ollama <-> 개발용 외부 고사양 모델 전환. 코드 수정 없이 환경변수만.</mark>
* [ ] 시스템 프롬프트 문구, 스키마 `desceiption`문구 (`prompt.py`)\
  &#x20;<mark style="color:$info;">단, 아래 ③의 실측 경고를 먼저 읽을 것, 분량 배분을 바꾸면 답변 길이가 통제되지 않을 수 있다.</mark>
* [ ] 생성 파라미터 (`temperature`, `max_tokens`)와 ollama 전용 옵션 (`keep_alive`, `num_ctx`, `num_thread`)\
  <mark style="color:$info;">후자는 로컬 엔드포인트일 때만 적용하도록 이미 분기해두었다. (</mark><mark style="color:$info;">`IS_LOCAL`</mark><mark style="color:$info;">).</mark>
* [ ] 벡터DB 실제 구현체, 임베딩 모델, 유사도 알고리즘, `top_k`값\
  <mark style="color:$info;">search()의 입출력만 계약대로 지키면 내부는 전부 자유.</mark>
* [ ] RDB 실제 엔진, 계약에 없는 부가 컬럼\
  <mark style="color:$info;">민원, 답변 초안, 상태 세 개지 개념만 유지되면 세부 스키마는 자유.</mark>

***

## ③ 자주 터질 만한 문제와 확인 순서

{% hint style="danger" %}
**실측으로 확인된 사례:** 시스템 프롬프트에서 분량, 형식 지시(5문장 이내 등)를 전부 빼고 스키마 description에만 남겼더니, 3b 모델 답변이 길이 통제를 잃고 `max_token`에서 JSON이 중간에 잘리는 문제가 발생했다(`finish_reason: length`). \
시스템 프롬프트와 스키마 description을 _지시의 무게중심 이&#xB3D9;_&#xC73C;로 착각해 한쪽을 통째로 비우면 이 문제가 재현된다.
{% endhint %}

| 증상                                         | 먼저 확인할 것                                                                                                                                                                                                                                                                               |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 생성 결과가 `JSONDecodeError`로 죽는다              | <ol><li>로그에 찍힌 토큰 수가 <code>max_tokens</code>(기본 250)에 딱 걸렸는지 확인.</li><li>걸렸다면 최근에 시스템 프롬프트를 줄이고 description만 늘리지 않았는지 확인한다. 위 실측 사례와 같은 패턴.</li><li>모델을 바꿨다면(예: 7b) <code>response_format: json_schema</code>를 지원하는지 확인하고, 미지원 시 <code>json_object</code> 폴백 경로를 타는지 로그로 확인.</li></ol> |
| 로컬 ollama가 호출마다 느리다 / 모델이 매번 재로딩되는 느낌      | <ol><li><code>OPENAI_BASE_URL</code>이 <code>localhost</code>/<code>127.0.0.1</code> 형태를 유지하는지 확인한다. <code>IS_LOCAL</code> 판정이 문자열 매칭이라, URL 형식이 바뀌면 <code>keep_alive</code> 최적화가 조용히 꺼진다.</li><li> <code>ollama list</code>로 모델이 실제로 pull되어 있는지 확인.</li></ol>                          |
| 검색 결과(근거)가 이상하다 / 관련 없는 자료가 나온다            | <p></p><ol><li>벡터DB에 draft나 반려된 답변이 잘못 임베딩되지 않았는지 확인.</li><li>임베딩 트리거가 정말 발송 이벤트에만 붙어 있는지 코드에서 재확인.</li></ol>                                                                                                                                                                          |
| 답변이 규칙을 어긴다 (예: 유예 시간에 단속한다고 씀, 다른 언어가 섞임) | <ol><li>이건 코드 버그가 아니라 모델 한계일 수 있기 때문에코드부터 뒤지지 말 것.</li><li>같은 입력으로 2~3번 재실행해 재현율을 먼저 확인.</li><li>반복된다면 스키마 description을 더 구체적으로 다듬거나, <code>prompts.system_for()</code>의 tier 분기로 모델별 프롬프트 강도를 조정.</li></ol>                                                                           |
| 모델을 바꿨더니 전체가 갑자기 예외를 던진다                   | <ol><li> <code>call()</code>의 try/except가 <code>json_schema</code> → <code>json_object</code> 폴백을 타는지 확인.</li><li>그래도 안 되면 새 엔드포인트가 OpenAI 호환 스펙 자체를 안 지킬 가능성이있기때문에계약 위반이 아니라 엔드포인트 쪽 문제인지부터 구분.</li></ol>                                                                             |

***

## ④ AI에게 코드 수정을 시켰을 경우 확인 할것 (반드시)



* [ ] ①의 계약 필드(스키마 `required`, 필드명)가 diff에서 그대로인지 직접 눈으로 확인\
  <mark style="color:$info;">"타입체크 통과"와 "필드가 안 바뀜"은 다른 얘기다. 반드시 diff를 읽을 것.</mark>
* [ ] `search()` / `call()`의 파라미터 이름 · 순서가 유지됐는지 확인\
  <mark style="color:$info;">AI는 리팩터링하면서 시그니처를 슬쩍 바꾸는 경우가 있다.</mark>
* [ ] 실제로 로컬 ollama로 한 번 돌려서 정상 동작을 확인\
  <mark style="color:$info;">코드가 그럴듯해 보이는 것과 실제로 동작하는 것은 다르기 때문에 최소</mark> <mark style="color:$info;"></mark><mark style="color:$info;">`python generate.py --stage3`</mark> <mark style="color:$info;"></mark><mark style="color:$info;">한 번은 실행.</mark>
* [ ] 출력된 답변 본문을 눈으로 읽고, 모델이 규칙을 "지키는 대신 언급"하고 있지 않은지 확인\
  <mark style="color:$info;">3b급 모델은 시스템 프롬프트 규칙이 늘어나면 답변 본문에 "저는 규칙에 따라\~" 식으로 메타 발화를 하는 경향이 있다. AI가 시스템 프롬프트에 규칙을 더 추가하도록 고쳤다면 특히 이 증상을 확인.</mark>
* [ ] 시스템 프롬프트와 스키마 description을 "동시에" 늘리지 않았는지 확인\
  <mark style="color:$info;">③의 실측 사례 그대로 재현될 수 있다. 한쪽을 늘렸다면 다른 쪽은 그대로 두거나 줄여야 한다.</mark>

***

## ⑤ 배포, 데이터, 서버 관련 인수자 체크체크



* [ ] 운영 서버에 ollama가 떠 있고, 필요한 모델이 `ollama pull`로 받아져 있는지 확인\
  &#x20;<mark style="color:$info;">`ollama list`</mark><mark style="color:$info;">로 확인. 7b급은 4\~5GB, 디스크 · 네트워크 여유를 미리 확인.</mark>
* [ ] 환경별(로컬 · 개발 · 운영) `OPENAI_BASE_URL` / `OPENAI_API_KEY` / `MODEL` 값이 서로 섞이지 않았는지 확인 <mark style="color:$info;">운영 배포에 개발용 외부 API 키가 그대로 남아있으면 안 된다.</mark>
* [ ] 벡터DB(근거 코퍼스) 백업 체계가 있는지 확인\
  <mark style="color:$info;">이 코퍼스가 사실상 서비스 품질 그 자체.</mark>\ <mark style="color:$info;">유실되면 과거 승인 답변 이력 기반으로만 복구 가능하고 시간이 오래 걸린다.</mark>
* [ ] 민원 원문에 개인정보가 포함될 수 있다는 전제로 로그 · 백업을 점검\
  <mark style="color:$info;">안전신문고 특성상 민원 내용에 이름 · 연락처 · 차량번호 등이 그대로 들어올 수 있다.</mark>\ <mark style="color:$info;">로그에 평문으로 남지 않는지 확인.</mark>
* [ ] 검색부가 아직 mock이라는 점을 배포 전에 반드시 인지\
  <mark style="color:$info;">실제 벡터DB 연동으로 전환할 때 ①의</mark> <mark style="color:$info;"></mark><mark style="color:$info;">`search()`</mark> <mark style="color:$info;"></mark><mark style="color:$info;">계약을 그대로 지켜 구현할 것. 계약을 벗어나면</mark> <mark style="color:$info;"></mark><mark style="color:$info;">`generate.py`</mark> <mark style="color:$info;"></mark><mark style="color:$info;">쪽도 같이 고쳐야 한다.</mark>
* [ ] `num_thread` 등 하드코딩된 CPU 자원 값이 실제 서버 코어 수에 맞는지 확인\
  <mark style="color:$info;">지금 값(4)은 로컬 개발 머신 기준. 운영 서버 스펙이 다르면 DB · 다른 프로세스와의 자원 경합을 다시 계산.</mark>

***





<mark style="color:$info;">이 문서는 프로토타입 단계 기준으로 작성했다.</mark>\ <mark style="color:$info;">RDB, 벡터DB가 실제로 붙으면</mark> [<mark style="color:$info;">아키텍처 다이어그램</mark>](undefined.md#undefined-2)<mark style="color:$info;">과</mark> [<mark style="color:$info;">①의 계약 목록</mark>](undefined.md#id-1)<mark style="color:$info;">을 함께 갱신하세용</mark>
