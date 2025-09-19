# SLM AI 병렬화 정보 요약

## SLM(Small Language Model) 개요
- SLM은 LLM(Large Language Model)의 소형 버전으로, 일반적으로 3B(30억) 파라미터 이하의 모델을 지칭
- 엣지 디바이스에서 실행 가능할 정도로 가벼운 모델
- 추론 속도가 빠르고 자원 소모가 적음

## SLM 병렬화 기술
1. **학습 단계 병렬화**
   - "Language model training is parallelized (tokens+masking trained in parallel), but the inference is calculated token-by-token"
   - 학습 과정에서는 토큰과 마스킹이 병렬로 처리됨
   - 추론 과정은 토큰별로 순차적으로 계산됨

2. **데이터 병렬 처리(Data Parallelism)**
   - 여러 GPU에 동일한 모델을 복제하고 다른 데이터 배치를 처리
   - 완전 샤딩 데이터 병렬 처리(FSDP: Fully Sharded Data Parallelism) 기법 활용
   - 모델 파라미터와 학습 데이터를 데이터 병렬 방식으로 분산

3. **모델 병렬 처리(Model Parallelism)**
   - 대형 모델을 여러 장치에 분할하여 처리
   - SLM은 크기가 작아 모델 병렬화보다 데이터 병렬화가 더 효율적일 수 있음

4. **3D 병렬화**
   - 데이터 병렬화, 모델 병렬화, 텐서 병렬화를 조합한 고급 기법
   - 대규모 AI 모델 학습에 주로 사용

## SLM 병렬화의 이점
- 학습 시간 단축
- 홈 그레이드 GPU로도 SLM 재학습 가능
- R&D 과정 가속화 및 아이디어 빠른 테스트 가능
- 엣지 디바이스에서 효율적인 실행 지원
