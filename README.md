# 고속도로 차로차단 공사의 사전 정체 위험 예측과 차단 위치 효과 검증

인공지능과 건설환경공학 10조 (강성, 박형건, 이진우, 홍치우)

공사 계획 정보만으로 고속도로 차로차단 공사의 정체 위험을 미리 예측하고,
막는 차로의 위치(1차로 또는 바깥차로)가 정체에 영향을 주는지 검증했습니다.

## 파일

| 파일 | 내용 |
|---|---|
| work_zone_congestion_colab.ipynb | 모든 실험을 재현하는 코랩 노트북 |
| colab_data_busfilter.zip | 입력 자료 (버스전용차로 감지기 사례를 뺀 vds_model_main.csv: 편도 2차로, vds_model_3lane.csv: 편도 3차로 이상) |
| results_colab.zip | 실험 결과 (out/: 결과 표, figures/: 그림 5장, run_experiments.py, make_report.py) |

## 실행 방법

1. 노트북을 Colab에서 엽니다.
   https://colab.research.google.com/drive/1aGmN1uTpiImyjDc3aUt_ojMbc2jyLTmd?usp=sharing
2. 런타임 → 런타임 유형 변경 → T4 GPU를 선택합니다.
3. 위에서부터 차례로 Shift+Enter로 실행합니다.
4. 2번 셀에서 이 저장소의 colab_data_busfilter.zip을 업로드합니다.
5. 30~60분 뒤 마지막 셀이 results_colab.zip(표, 그림, 실패 사례)을 내려받습니다.
   결과는 이 저장소의 results_colab.zip과 같아야 합니다.

## 자료 출처

한국도로공사 공사정보 공개 인터페이스와 고속도로 공공데이터 포털의 공개 자료를 사용했습니다.
자료를 처음부터 다시 받으려면 공사정보 인터페이스 인증키(각자 발급)가 필요합니다.

## 발표용 웹 데모

https://claude.ai/artifact/1jkr52yCPv7X2bfswBBgjf
