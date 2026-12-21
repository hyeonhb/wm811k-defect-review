# 웨이퍼 결함을 두 번 판별할 가치가 있을까?

[실행 결과가 포함된 노트북](analysis.ipynb) · 황보현 · 데이터사이언스 수업 팀 프로젝트 중 직접 설계하고 실행한 개인 실험

국소 결함(Loc)과 긁힘(Scratch) 예측을 이진 분류기로 다시 확인했다. 테스트 웨이퍼 5,104장 중 최종 판단이 바뀐 것은 **18장**이었다. 6건을 바로잡았고 정답 7건을 오답으로 바꿨다. 나머지 5건은 다른 오답으로 바뀌었다.

![재판정으로 바로잡은 오류 6건, 새로 발생한 오류 7건, 다른 오답으로 바뀐 사례 5건](comparison.png)

## 어떤 예측을 다시 봤나

1. WM-811K에서 라벨이 없거나 정상으로 표시된 맵을 제외했다. 남은 25,519장을 불량 유형별 비율을 맞춰 학습 20,415장과 테스트 5,104장으로 나눴다.
2. 맵 테두리를 자르고 불량 위치만 남겼다. 종횡비를 유지하며 42×42 격자에 배치한 뒤 픽셀, 위치별 분포, Radon 투영, 연결 영역의 모양을 합쳐 1,830개 특징을 만들었다.
3. LightGBM으로 8가지 유형을 분류했다. 최고 점수가 0.8 미만인 Loc과 Scratch 예측에만 투영과 모양 특징 48개를 쓰는 이진 분류기를 적용했다. 해당 유형 점수가 0.5 미만이면 기존 후보를 제외하고 다시 골랐다.

원래 실험의 순서를 유지해 Loc을 먼저 검토하고 이후 Scratch를 검토했다. 같은 웨이퍼를 두 번 검토할 수도 있으므로 그림에서는 최초 예측과 최종 예측이 달라진 웨이퍼만 한 번씩 셌다. 이 오류 분석은 수업 실험을 정리하며 추가했다.

| 평가 지표 | 1차 분류 | 재판정 후 |
|---|---:|---:|
| 정확도 | 91.22% | 91.20% |
| 균형 정확도 | 86.33% | 86.39% |
| Macro F1 | 0.8718 | 0.8724 |
| Loc F1 | 0.8088 | 0.8094 |
| Scratch F1 | 0.7309 | 0.7317 |

두 유형의 F1은 각각 0.001 미만 올랐다. 이번 실험 결과만으로는 모델 두 개를 더 유지할 이유가 약했다. 1차에서 다른 유형으로 분류된 실제 Loc과 Scratch는 재검토 대상에서 빠질 수 있다. 다음 실험에서는 이 사례를 먼저 살펴볼 계획이다.

**해석의 범위**　불량 유형이 부여된 웨이퍼만 대상으로 했다. 양품 판별 성능은 측정하지 않았다. 웨이퍼 단위의 단일 분할이라 동일한 제조 로트가 양쪽에 포함될 수 있다. 새 로트에 대한 일반화는 별도 평가가 필요하다.

## 데이터와 권리

[Kaggle의 qingyi 배포본](https://www.kaggle.com/datasets/qingyi/wm811k-wafer-map)은 [배포 메타데이터](https://www.kaggle.com/api/v1/datasets/view/qingyi/wm811k-wafer-map)에 **CC0: Public Domain**으로 표시되어 있다. 이 표기는 해당 배포본에 관한 것이다. 저장소에는 원자료, 개별 웨이퍼 이미지, 학습 모델을 포함하지 않았다.

배포처에서 받은 파일을 풀어 `data/LSWMD.pkl`로 둔다. Pickle은 읽을 때 임의의 코드가 실행될 수 있다. 출처를 신뢰하고 직접 확인한 파일만 사용한다.

특징 설계 참고 문헌　M.-J. Wu, J.-S. R. Jang, J.-L. Chen (2015). [Wafer Map Failure Pattern Recognition and Similarity Ranking for Large-Scale Data Sets](https://doi.org/10.1109/TSM.2014.2364237). IEEE Transactions on Semiconductor Manufacturing, 28(1), 1–12.

## 실행 방법

Python 3.13 환경에서 실행했다. 저장소 루트에서 아래 명령을 실행하고 JupyterLab에서 `analysis.ipynb`를 열어 **Restart Kernel and Run All Cells**를 선택한다.

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyterlab
```

다른 로컬 경로를 사용하려면 JupyterLab 실행 전에 데이터 파일이 든 폴더를 환경 변수 `RESEARCH_DATA`로 지정한다. 데이터 다운로드와 업로드는 자동으로 수행하지 않는다.

macOS에서는 LightGBM을 위해 OpenMP 런타임이 필요할 수 있다. 전체 실행은 약 2GB의 원본과 특징 행렬을 메모리에 올린다.
