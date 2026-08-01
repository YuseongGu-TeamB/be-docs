---
description: RAG 기반 답변 초안 생성 파이프라인, 전체 구조, 데이터흐름, 인수 후 실수를 줄이기 위한 체크리스트
---

# 안전신문고 민원 답변 자동화 시스템

***

[현재 구현 상태](undefined.md#undefined)    [아키텍처](undefined.md#undefined-2)    [범례](undefined.md#undefined-3)   [건들면 안 되는 것](undefined.md#id-1)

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

## 절대 합의 없이 수정 금지한 것과 자유롭게 수정 가능 한것

인터페이스 계약(입출력 스펙)은 고정이고, 그 계약만 지키면 내부 구현은 자유롭게 바꿔도 된다.

<table><thead><tr><th width="368.4000244140625">🔶주황색 - 절대 합의 없이 수정 금지</th><th width="341.99688720703125">🟦파란색 점선 - 자유롭게 수정 가능</th></tr></thead><tbody><tr><td>인터페이스 계약. 입출력 스펙이 고정된 경계<br>이름, 필드, 타입을 바꾸면 파이프라인 전체가 깨짐</td><td>내부 구현부. 계약만 지키면 알고리즘, 모델, 문구, 파라미터를 자유롭게 바꿔도 된다.</td></tr></tbody></table>

| ⚪원통                                                 | 🟡노랑색                           |
| --------------------------------------------------- | ------------------------------- |
| 데이터 저장소 (RDB, 벡터DB). 상태 전이 규칙과 저장하는 요소의 정의가 계약에 해당함 | 자동화가 아니라 사람이 직접 개입해 판단, 승인하는 지점 |

***

### 인수인계 체크리스트

이런 상황이면 보통 이 부분이 원인이니 이 부분부터 보면 좋다.

## ①절대 건들면 안되는 부분

* [ ] call()의 출력 JSON 필드 구성 (answer, approach, used\_sources, assumptions, baseline의 is\_info\_sufficient 등)\
  <mark style="color:$info;">필드 이름 변경, 추가, 삭제 금지. prompt.py의 각 \*\_SCHEMA가 이 계약 그 자체이기 때문에</mark>

> <mark style="background-color:red;">RDB 저장 로직과 이후 화면 표시 로직이 전부 이 필드 이름을 그대로 참조한다. 여기 하나만 바뀌어도 이미 저장된 draft와 새로 생성되는 draft의 구조가 달라진다.</mark>

* [ ] search(query, top\_k)의 입출력 형태\
  <mark style="color:$info;">입력: 문자열 춰리, top\_K</mark>\ <mark style="color:$info;">출력: \[{"content": ..., "search": ...}, ...] 형태의 리스트</mark>

> <mark style="background-color:red;">지금은 mock이지만, 실제 벡터DB로 교체할 때 이 형태를 그대로 지켜야 generate.py의 나머지 코드를 한 줄도 안 건드리고 검색부만 갈아 끼울 수 있다.</mark>

* [ ] 벡터DB 임베딩 대상의 정의 (승인 후  발송된 답변만 임베딩)\
  <mark style="color:$info;">draft 상태나 반려된 답변은 절대 임베딩하지 않는다.</mark>

> <mark style="background-color:red;">가장 중요!!!!!!! 검증되지 않은 초안이 근거 코퍼스에 섞이면, 다음 생성이 그 초안을 근거로 삼고, 그 결과가 다시 임베딩 되는 식으로 품질이 스스로 나빠지는 루프가 생긴다. 되돌리려면 코퍼스에서 오염된 항목을 골라내야 하기 때문에 곤란해진다</mark>

*

