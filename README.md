# DS-RAG Framework Demo

**"A가 설립한 회사가 인수한 스튜디오의 첫 작품은?" — 이런 질문을 RAG는 왜 자주 틀릴까?**

여러 문서를 거쳐야 답이 나오는 질문(멀티홉 QA)은 보통 질문을 쪼개서(Query Decomposition) 검색합니다. 문제는 쪼개는 과정에서 "누가-무엇을-했는지"의 연결 구조가 끊긴다는 것 — 연결이 끊긴 서브쿼리는 엉뚱한 문서를 가져옵니다. **DS-RAG는 질문을 그래프로 구조화해서, 이 연결을 보존한 채 분해하는 프레임워크**입니다.

이 연구는 SCIE 논문으로 출판됐습니다: [A Dynamic-Selection-Based, Retrieval-Augmented Generation Framework](https://www.mdpi.com/2079-9292/14/4/659) (Electronics 14(4):659, 2025)

**Live Demo**: https://syoooooung.github.io/ds-rag-demo/

## 데모에서 볼 수 있는 것

예시 질문을 고르면 질문 하나가 답이 되기까지의 과정을 모션으로 보여줍니다. 단일 `index.html`(의존성 없음)이며, 응답·유사도·어텐션 값은 사전 구성된 샘플입니다.

1. **입력** — 예시 질문 3개 (논문 Figure 2 예시, Table 5 예시, 개체 3개짜리)
2. **EPQD · 분절** — 접속사·쉼표에 불이 켜지고 조각으로 갈라짐 (규칙, LLM 없음)
3. **EPQD · 하위 질문 생성** — 조각 + 원 질문 전체 → LLM → 조각당 하위 질문 1개, 보존된 개체 표시
4. **검색** — 하위 질문마다 벡터 DB에서 top-3 청크
5. **DICS · 선택 기준** — 개체 → 트리플 → 하나의 질문 그래프로 합침 → 코어 노드 → 가지마다 선택 기준 1개
6. **DICS · GS 모델** — 노드 텍스트 임베딩 → GAT 어텐션(α)으로 기준 임베딩 → 청크 임베딩과 코사인 유사도 → 기준당 청크 1개
7. **LLM** — 고른 청크 + 원 질문만 프롬프트에 → 답변 → 근거 강조

컨트롤: 다음 단계 ⏭ · 재생 속도 1×/2× · 다시 ↻. `prefers-reduced-motion`이면 모션 없이 결과만 표시합니다.

## 결과 (논문 기준)

- Retrieval F1: LangChain 기반 QD **0.596 → DS-RAG 0.877 (+28.1%p)** — 동일 Retriever/LLM, HotpotQA 기반
- Ground-truth 문서 Recall 안정적 증가, 불필요한 청크 선택 감소

---

3인 팀 캡스톤(1년)으로 진행해 논문 출판과 총장상 수상까지 이어진 프로젝트입니다. 실험 코드는 [capstone_design](https://github.com/syoooooung/capstone_design), 설계 상세와 회고는 [케이스 스터디](https://syoooooung.github.io/portfolio/works/ds-rag.html)에 있습니다.
