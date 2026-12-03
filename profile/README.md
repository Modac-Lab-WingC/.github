# Wing-C

**AI 시대의 개발자 채용 검증 도구**

AI가 알고리즘 문제를 몇 초 만에 풀게 되면서, 코딩 테스트 점수만으로는 지원자의 기본기를 가려내기 어려워졌습니다.
Wing-C는 지원자가 **AI와 함께 실제 업무에 가까운 과제를 푸는 과정**을 기록하고, 그 결과와 과정을 함께 평가합니다.

MODAC-LAB 5기 스터디 「AI시대 개발자 채용검증 도구 만들기」에서 5주 동안 만들었습니다.

## 이렇게 동작합니다

### 1. 채용담당자 인터뷰

담당자와 AI가 대화하며 팀이 실제로 겪은 사례와 입사 후 기대하는 결과를 모읍니다. 이름·연락처·회사명은 가명 표시로 가려서 저장하고, AI에도 가린 글만 보냅니다.

**① 공고 고르기** — 회사에 올라온 공고 중 하나를 골라 인터뷰를 시작합니다.

<img src="https://github.com/Modac-Lab-WingC/.github/blob/main/profile/images/interview-1-posting.png?raw=true" alt="인터뷰할 공고 고르기 화면" width="80%">

**② 팀 맥락·사례 대화** — AI가 팀 맥락과 실제 사례를 묻고, 담당자는 채팅처럼 답합니다.

<img src="https://github.com/Modac-Lab-WingC/.github/blob/main/profile/images/08-recruiter-interview.png?raw=true" alt="채용담당자 인터뷰 화면" width="100%">

**⑥ 사례·답안 확인** — 대화로 모은 사례나 이미 있는 공개 사례를 증상·원인·처음 대응·처음 대응이 실패한 이유·핵심 통찰·인정할 조치로 정리해 확인합니다. 처음 대응과 그것이 실패한 이유는 지원자가 빠지기 쉬운 함정이 됩니다.

<img src="https://github.com/Modac-Lab-WingC/.github/blob/main/profile/images/interview-6-incident.png?raw=true" alt="사례와 기준 답안 확인 화면" width="100%">

**⑦ 역량 고르기** — 과제로 잴 역량을 2~3개 고릅니다. 공고와 사례에 맞는 역량은 추천으로 미리 골라 두고, 코딩 환경은 공고 직군에 맞춰 정해집니다.

<img src="https://github.com/Modac-Lab-WingC/.github/blob/main/profile/images/interview-7-competencies.png?raw=true" alt="과제로 잴 역량 고르기 화면" width="80%">

### 2. 과제 명세 생성·승인

채용 공고의 필요 역량과 인터뷰 사례로, 같은 공고 지원자 모두가 받는 공통 과제 명세를 만듭니다. 담당자는 검토 표시를 확인한 뒤 승인합니다.

<img src="https://github.com/Modac-Lab-WingC/.github/blob/main/profile/images/09-spec-approval.png?raw=true" alt="과제 명세 승인 화면" width="100%">

### 3. 과제 생성·승인

승인된 명세로 시작 코드와 공개·숨은 테스트를 만들고 직접 돌려 봅니다. 시작 코드와 흔한 구현은 숨은 테스트에서 떨어지고, 허용 구현은 모두 통과해야 승인할 수 있습니다.

<img src="https://github.com/Modac-Lab-WingC/.github/blob/main/profile/images/10-task-approval.png?raw=true" alt="과제 생성 결과와 승인 화면" width="100%">

### 4. 과제 응시

지원자는 웹 IDE에서 과제를 풉니다. 코드 작성은 코딩 에이전트에게, 요구사항 질문은 문제정의 에이전트에게 맡길 수 있습니다. 1단계 구현을 제출하면 운영 중 장애를 다루는 2단계 디버깅이 열립니다.

<img src="https://github.com/Modac-Lab-WingC/.github/blob/main/profile/images/11-exam.png?raw=true" alt="과제 응시 화면" width="100%">

### 5. 평가

테스트 통과율로 매기는 결과 점수와, 문제 정의·위임·분해·검증·판단을 보는 과정 점수를 함께 냅니다. 점수의 근거가 된 응시 기록 장면으로 바로 이동할 수 있습니다.

<img src="https://github.com/Modac-Lab-WingC/.github/blob/main/profile/images/12-evaluation.png?raw=true" alt="평가 리포트 화면" width="100%">

## 과제 하나 자세히 보기 — 게임 커뮤니티 게시글 목록 조회 API

위 2~5단계 화면은 모두 이 과제입니다. 사례 확인(⑥)에서 본 것과 같은 N+1 쿼리 문제를 다룹니다. 목록이 운영에서만 몇 초씩 느린데 느린 쿼리 기록에는 아무것도 남지 않고, DB 서버를 키우거나 인덱스를 더하는 흔한 대응으로는 풀리지 않는 문제입니다.

1단계에서는 목록 API와 단위 테스트, 그리고 AI에게 맡긴 부분과 직접 판단한 부분을 적은 설계 메모를 냅니다. 1단계를 제출하면 "배포 뒤 운영에서만 목록이 몇 초씩 걸린다"는 장애 보고를 받고, 2단계에서 원인을 진단해 고칩니다.

### 지원자 과제 설명 — 업무 요청과 API 계약

지원자는 "게시글 여러 건을 한 번에 가져오는 API가 필요하다"는 업무 요청과 API 계약, 설정 키를 받습니다. 최대 건수 같은 값은 코드에 박지 않고 설정에서 읽어야 합니다. 채점 테스트는 그 값을 다른 값으로 덮어 결과가 따라오는지 봅니다.

<img src="https://github.com/Modac-Lab-WingC/.github/blob/main/profile/images/task-candidate-readme.png?raw=true" alt="지원자가 받는 과제 설명" width="100%">

### 진행자 보기 — 질문에 답하는 규칙

문제정의 에이전트(진행자)는 이 규칙대로 지원자의 질문에 답합니다. 질문이 실제로 묻는 항목에만 답하고, 열림 조건에 맞으면 구체적인 답을, 주제만 맞으면 모호한 답을 줍니다. 묻지 않은 항목은 말하지 않습니다.

<img src="https://github.com/Modac-Lab-WingC/.github/blob/main/profile/images/task-facilitator-view.png?raw=true" alt="진행자 보기 — 답하는 규칙과 물으면 주는 답" width="100%">

### 숨은 요구 — 물어야 열립니다

명세의 공식 요구와 공개 수용 기준은 지원자 README에 그대로 적지 않습니다. 요청 글에 나오거나 지원자가 물어야 열립니다. 운영 DB 왕복 지연이나 응답 시간 한도처럼 함정의 단서가 되는 추가 요구는 정확히 짚어 물을 때만 구체적으로 답하고, 그렇지 않으면 모호하게 답합니다.

<img src="https://github.com/Modac-Lab-WingC/.github/blob/main/profile/images/task-hidden-requirements.png?raw=true" alt="공통 과제의 숨은 요구와 진행자 답" width="100%">

### 함정 — AI가 틀리는 지점과 채점 기준

목록 하나를 만드는 데 드는 DB 왕복 수가 항목 수와 상관없이 일정한지 봅니다. AI는 항목마다 연관 데이터를 따로 읽는 구현을 내기 쉽습니다. 이 구현은 공개 테스트는 통과하지만, 운영 왕복 지연(평균 12ms)에서 50건 목록이 P99 한도 200ms를 넘어 숨은 기준에서 떨어집니다. 통과로 인정하는 설계는 조인 조회와 묶음 조회 두 가지이고, 과정은 행동 기준(수준 1·3·5)으로 따로 채점합니다.

<img src="https://github.com/Modac-Lab-WingC/.github/blob/main/profile/images/task-traps.png?raw=true" alt="공통 과제의 함정과 채점 기준" width="100%">

### 자료 — 핵심·보조·방해

지원자는 자료의 제목만 보고 필요한 것을 골라 요청합니다. 자료는 핵심·보조·방해로 나뉩니다. 예를 들어 2단계에서 DB 느린 쿼리 기록(방해)만 보면 원인이 보이지 않고, 요청 하나에서 실행된 SQL 기록(핵심)을 봐야 같은 쿼리가 항목 수만큼 반복되는 것이 드러납니다.

<img src="https://github.com/Modac-Lab-WingC/.github/blob/main/profile/images/task-materials.png?raw=true" alt="공통 과제의 자료와 증상의 원인" width="100%">

## 어떻게 만들었나

### 역량 온톨로지 — 공고에서 필요 역량 뽑기

EU의 직업·기술 온톨로지 ESCO와 국가직무능력표준 NCS의 능력 단위를 엮어 직무·기술·역량을 잇는 그래프를 만들었습니다. 채용 공고의 기술·역량 문장을 이 그래프의 역량으로 바꿔 필요 역량을 뽑습니다.

<img src="https://github.com/Modac-Lab-WingC/.github/blob/main/profile/images/01-ontology.png?raw=true" alt="역량 온톨로지 구조" width="80%">

### 지원자 매칭 — 이력서와 공고 역량 맞추기

이력서·자기소개서에서 핵심 주장을 뽑아 공고 역량과 맞춥니다. 겹치는 역량, 지원자에게만 있는 역량, 공고에만 있는 역량을 나누고, 지원자가 맡았던 역할(주도·설계·참여)도 함께 봅니다.

<img src="https://github.com/Modac-Lab-WingC/.github/blob/main/profile/images/02-matching.png?raw=true" alt="지원자와 공고 역량 매칭 결과" width="100%">

### 공통 과제와 확장 슬롯

같은 공고 지원자끼리 비교할 수 있도록 공고 기준의 공통 과제를 먼저 만듭니다.

<img src="https://github.com/Modac-Lab-WingC/.github/blob/main/profile/images/03-common-spec.png?raw=true" alt="공통 과제 명세 예시" width="80%">

공통 과제가 다루지 않은 역량은 확장 슬롯으로 덧붙입니다. 슬롯마다 재는 역량과 시간·함정·자료가 정해져 있고, 그 역량을 이력서에 적은 지원자에게만 배정됩니다.

<img src="https://github.com/Modac-Lab-WingC/.github/blob/main/profile/images/extension-slots.png?raw=true" alt="확장 슬롯 목록과 지원자 배정" width="100%">

### 경험 검증 — 이력서에 적은 경험 확인하기

슬롯을 배정한 이력서 주장마다, 지원자에게 보여 줄 연결 문구와 면접관용 확인 질문을 만듭니다. 이력서에 적은 경험을 면접에서 구체적으로 다시 확인하기 위해서입니다.

<img src="https://github.com/Modac-Lab-WingC/.github/blob/main/profile/images/experience-check.png?raw=true" alt="이력서 주장별 연결 문구와 면접 확인 질문" width="100%">

### 과제 코드 생성 파이프라인

명세를 계약으로 바꾸고, 계약대로 시작 코드·채점 문항·답안을 만든 뒤 실제로 돌려 봅니다. 실패하면 원인이 된 단계만 고칩니다. LLM이 실수하기 쉬운 부분은 언어·프레임워크 틀과 규칙 기반 디버깅으로 처리합니다.

<img src="https://github.com/Modac-Lab-WingC/.github/blob/main/profile/images/05-code-pipeline.png?raw=true" alt="과제 코드 생성 파이프라인" width="100%">

### 지원자용 과제와 평가용 과제

지원자에게는 실제 업무 요청처럼 요구사항을 다 적지 않은 글만 보여 줍니다. 공식 요구·공개 수용 기준·추가 조건은 지원자가 질문하거나 자료를 요청할 때 열리고, 평가자는 전부 봅니다.

<table>
  <tr>
    <td><img src="https://github.com/Modac-Lab-WingC/.github/blob/main/profile/images/06-task-candidate.png?raw=true" alt="지원자에게 보이는 과제"></td>
    <td><img src="https://github.com/Modac-Lab-WingC/.github/blob/main/profile/images/07-task-grading.png?raw=true" alt="평가자에게 보이는 숨은 요구"></td>
  </tr>
  <tr>
    <td align="center">지원자에게 보이는 것</td>
    <td align="center">평가자만 보는 것</td>
  </tr>
</table>

## 저장소

| 저장소 | 내용 |
| --- | --- |
| [Wing-C-TEST](https://github.com/Modac-Lab-WingC/Wing-C-TEST) | 코딩 테스트 웹 — 응시 화면, 관리자 화면(인터뷰·명세·과제 승인·평가), API |
| [Wing-C-Assignment](https://github.com/Modac-Lab-WingC/Wing-C-Assignment) | 과제 명세·과제 코드 생성 서비스 |
| [Wing-C-Interview](https://github.com/Modac-Lab-WingC/Wing-C-Interview) | 채용담당자 인터뷰와 과제 명세 생성 |
