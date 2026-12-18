# 레퍼런스

[← 프로젝트](../README.ko.md) · [English](./README.md) · **한국어**

**그리퍼가 x = 100 mm에 있을 때, “오른쪽으로 20 mm”와 “x = 120 mm로 이동”은 같은 결과를 낼까?** 오른쪽을 +X로 정하면 목표점은 같다. 이 프로젝트는 명령을 표현하는 방식에 따라 성공률과 작업 시간이 달라지는지 GPT API와 Skydive GUI에서 비교한다.

아래 수치는 각 연구에서 보고한 결과다. **실험 적용**은 이 프로젝트를 위한 제안이다. 연구마다 과제와 관측 정보가 다르므로 성공률은 같은 연구 안에서 비교한다.

| 연구 주제 | 관련 논문 |
| --- | --- |
| [상대 이동과 절대 위치](#상대-이동과-절대-위치) | [Astranomy](#01-astranomy) · [UMI](#02-umi) · [Action space design](#03-action-space-design) · [OC-VLA](#04-oc-vla) |
| [API와 GUI 제어](#api와-gui-제어) | [VIA](#05-via) · [Show-Harness](#06-show-harness) · [GUI and API](#07-gui-and-api) · [FAEA](#08-faea) |
| [시각 정보와 작업 시간](#시각-정보와-작업-시간) | [PIVOT](#09-pivot) · [EASG](#10-easg) · [RoboDawn](#11-robodawn) · [Agent as Policy](#12-agent-as-policy) |
| [로봇팔 구조와 실물 검증](#로봇팔-구조와-실물-검증) | [AnyBody](#13-anybody) · [EmbodiX](#14-embodix) · [Mirage](#15-mirage) · [SIMPLER](#16-simpler) |

## 상대 이동과 절대 위치

### 01. Astranomy

[Astranomy: An empirical study of GPT-6 Astra as a native robot policy](https://research.nvidia.com/labs/srl/projects/astranomy/)<br>
Jenai Xuning Yang et al. · CoRL 2026 · Late-Breaking Report · §2.2 · Fig. 6 · Fig. 10

GPT-6 Astra가 카메라 세 대의 영상으로 그리퍼 목표를 직접 생성하도록 하고, 시뮬레이션 30개 작업에서 명령 형식을 바꿨다.<br>
조건별 150회에서 성공률은 절대 목표 72.7%, 직전 목표 기준 이동 66.0%, 현재 관측 위치 기준 이동 64.7%였다.<br>
별도 실험에서 그리퍼와 카메라의 기하 정보를 기본 프롬프트에 함께 추가하자 직접 제어 성공률이 19.3%에서 72.7%로 올랐다.<br>
**실험 적용** · 상대 이동의 기준점을 명시하고, 두 명령 형식에 같은 기하 정보를 제공한다.

### 02. UMI

[Universal Manipulation Interface: In-The-Wild Robot Teaching Without In-The-Wild Robots](https://www.roboticsproceedings.org/rss20/p045.html)<br>
Cheng Chi et al. · RSS 2024 · [Fig. 6 · §V-A](https://arxiv.org/html/2402.10329v1)

사람의 시범으로 학습한 정책이 한 번에 예측하는 궤적 전체를 현재 그리퍼 자세 기준으로 표현했다.<br>
실물 컵 정렬 과제 20회 중 현재 자세 기준은 20회, 직전 목표 기준은 16회, 절대 자세는 5회 성공했다.<br>
저자들은 절대 자세에서 나타난 편향이 SLAM 좌표계와 로봇 기준 좌표계 사이의 보정 오차에서 왔을 가능성을 제시했다.<br>
**실험 적용** · 실물 실험 전에 기준점 여러 곳에서 좌표 변환 오차를 측정해 명령 형식별 결과와 함께 기록한다.

### 03. Action space design

[Demystifying Action Space Design for Robotic Manipulation Policies](https://proceedings.mlr.press/v306/feng26ab.html)<br>
Yuchun Feng et al. · ICML 2026 · [Fig. 3 · Table 1](https://arxiv.org/html/2602.23408v1)

모방학습 정책이 이동량을 매 단계 누적하는 방식과 한 묶음의 동작을 모두 같은 시작점 기준으로 예측하는 방식을 비교했다.<br>
AgileX 로봇팔의 세 과제에서 시작점을 고정한 방식이 이동량을 누적하는 방식보다 높은 점수를 얻었다.<br>
컵 옮기기에서 ACT의 그리퍼 제어 점수는 시작점 기준 84.7점, 절대 목표 66.8점이었다. 이 점수에는 부분 수행도 반영된다.<br>
**실험 적용** · 다음 영상을 보기 전에 몇 개의 동작을 실행할지 두 조건에서 동일하게 정한다.

### 04. OC-VLA

[Grounding Actions in Camera Space: Observation-Centric Vision-Language-Action Policy](https://arxiv.org/abs/2508.13103)<br>
Tianyi Zhang et al. · AAAI 2026 · [Table II](https://arxiv.org/html/2508.13103v1)

카메라 외부 파라미터로 그리퍼 자세를 카메라 좌표계에 옮겨 모델이 영상과 같은 좌표계에서 동작을 예측하도록 학습했다.<br>
새 시점에서 실물 작업 15종을 평가했을 때 평균 성공률은 카메라 좌표계 54.0%, 로봇 기준 좌표계 41.3%였다.<br>
이 연구에서 제로샷의 대상은 학습 때 보지 못한 카메라 시점이다.<br>
**실험 적용** · 상대 이동과 절대 위치를 비교할 때 두 조건 모두 로봇 기준 XYZ축을 사용해 시점 효과를 분리한다.

[↑ 목록으로](#레퍼런스)

## API와 GUI 제어

### 05. VIA

[VIA: Visual Interface Agent for Robot Control](https://arxiv.org/abs/2607.11119v2)<br>
Hengyuan Hu et al. · arXiv 2026 · [Fig. 5 · Tables 1, 3, 8](https://arxiv.org/html/2607.11119v2)

에이전트가 화면에서 가상 그리퍼를 움직여 목표 자세를 미리 확인하고, 위치를 확정한 뒤에만 로봇을 움직인다.<br>
같은 관측과 제어기를 쓴 시뮬레이션 6개 과제에서 Codex Sol 5.6의 평균 성공률은 즉시 실행 25.0%, VIA 73.3%였다.<br>
별도의 실물 실험에서는 Codex Astra 6로 이동형 로봇 Stretch 4를 제어해 5개 과제에서 25회 중 24회 성공했다.<br>
**실험 적용** · GUI에서 목표를 수정한 횟수와 로봇이 실제로 움직인 횟수를 따로 센다.

### 06. Show-Harness

[Show-Harness: Just a VLM Agent Can Play Robots](https://arxiv.org/abs/2609.10522)<br>
Yanzhe Chen et al. · arXiv 2026 · [§3.2 · Fig. 10](https://arxiv.org/html/2609.10522v1)

화면에서 본 방향을 기준으로 한 칸씩 이동하는 명령을 정의하고, 로봇별 제어기가 이를 실제 이동으로 변환했다.<br>
블록과 바나나를 접시에 옮기는 실험에서 여섯 방향의 이름을 임의 기호로 바꿔도 동작 설명을 주면 기본 설정과 비슷한 성능을 냈다.<br>
같은 기호만 주고 설명을 생략하자 20회 중 1회만 성공했다.<br>
**실험 적용** · GUI 버튼과 API 명령에 축의 양의 방향, 거리 단위, 한 번에 이동하는 거리를 똑같이 설명한다.

### 07. GUI and API

[Computer-Use Agents Are Embodied Generalists](https://arxiv.org/abs/2611.09847)<br>
Pranjal Aggarwal & Sean Welleck · arXiv 2026 · [§3.2 · Table 2](https://arxiv.org/html/2611.09847v1)

같은 모델에 같은 입력과 기능을 제공하고, 화면 조작과 텍스트 API 호출로 네 가지 탐색·분할 과제를 풀게 했다.<br>
평가 점수를 100점 척도로 환산했을 때 경로 간 차이는 최대 4점이었다. 두 과제에서는 GUI가, 나머지 두 과제에서는 API가 앞섰다.<br>
평가 대상은 소프트웨어로 수행한 탐색과 영상·3D 분할이므로 실물 파지 성능은 이 결과로 판단할 수 없다.<br>
**실험 적용** · GPT API와 Skydive가 다른 모델이나 영상 전처리를 쓴다면 각 경로 안의 상대·절대 비교를 우선한다.

### 08. FAEA

[Demonstration-Free Robotic Control via LLM Agents](https://arxiv.org/abs/2601.20334v2)<br>
Brian Y. Tsui et al. · IROS 2026 · [§III-A · Table I](https://arxiv.org/html/2601.20334v2)

에이전트가 시뮬레이터 API 문서를 읽고, 그리퍼를 절대 좌표로 보내는 파이썬 코드를 작성해 여러 번 시험했다.<br>
시범을 주지 않고 재시도 횟수를 미리 제한하지 않은 조건에서 LIBERO 120개 과제의 성공률은 84.9%였다.<br>
에이전트는 시뮬레이터에서 물체의 정답 좌표와 그리퍼 상태를 직접 읽을 수 있었다.<br>
**실험 적용** · 시뮬레이터의 물체 좌표는 채점에만 쓰고 에이전트에 전달한 관측 항목과 구분해 기록한다.

[↑ 목록으로](#레퍼런스)

## 시각 정보와 작업 시간

### 09. PIVOT

[PIVOT: Iterative Visual Prompting Elicits Actionable Knowledge for VLMs](https://proceedings.mlr.press/v235/nasiriany24a.html)<br>
Soroush Nasiriany et al. · ICML 2024 · [Table 2 · Fig. 9](https://arxiv.org/html/2402.07872v1)

카메라 영상에 이동 후보를 그려 넣고, 시각 언어 모델이 선택한 방향 주변에서 후보를 다시 뽑아 다음 동작을 좁혀 갔다.<br>
음료 캔 집기 실험에서 후보 탐색을 3회 반복하고 모델을 병렬로 3번 호출한 조건에서 도달률은 100%, 파지 성공률은 67%였다.<br>
그리퍼가 물체에 가까워져 시야가 가려지면 파지와 들어 올리기 단계에서 동작 선택이 어려워졌다.<br>
**실험 적용** · 실패 영상을 볼 때 물체에 도달하지 못한 경우와 도달 후 놓친 경우를 구분한다.

### 10. EASG

[VLMs are Native Action Models: Unleashing the Manipulation Capabilities of VLMs with Explicit Action-Space Grounding](https://arxiv.org/abs/2610.12832)<br>
Jingkun Yi et al. · arXiv 2026 · [Fig. 2 · Table 8](https://arxiv.org/html/2610.12832v1)

그리퍼의 작업 기준점에 좌표축을 그려 넣고, 접근 방향으로 가장 가까운 표면까지의 실제 거리를 모델에 제공했다.<br>
실물 과제 여섯 가지에서 두 단서를 함께 사용했을 때 평균 성공률은 79.4%였다.<br>
같은 실험에서 좌표축 표시를 빼거나 거리 정보를 제거하자 각각 평균 성공률이 0%로 떨어졌다.<br>
**실험 적용** · 축 표시와 깊이 정보를 두 경로에 동일하게 제공하고, 한쪽에만 보이는 화면 단서가 있는지 확인한다.

### 11. RoboDawn

[Transferring the Intelligence of VLMs to Robotic Control](https://arxiv.org/abs/2609.22966)<br>
Meng-Hao Guo et al. · arXiv 2026 · [§3.2 · Fig. 3](https://arxiv.org/html/2609.22966v1)

두 집게 끝의 중점을 기준점으로 삼고, 모델이 고정된 공간 좌표축을 따라 이동하거나 그 축을 중심으로 회전하도록 했다.<br>
양팔 로봇 시뮬레이션인 RoboDojo의 42개 작업에서 허용 명령 수에 따라 성공률이 어떻게 바뀌는지 측정했다.<br>
시범 없이 허용 명령 수를 60개에서 240개로 늘리자 성공률이 23.7%에서 35.7%로 올랐다.<br>
**실험 적용** · 네 가지 제어 조건에 같은 명령 한도를 적용하고, 제한에 걸린 시행과 실제 이동 거리를 함께 기록한다.

### 12. Agent as Policy

[Agent as Policy for Robotic Manipulation](https://arxiv.org/abs/2609.12541v4)<br>
Mengzhao Jia et al. · arXiv 2026 · [§3.2 · Table 1](https://arxiv.org/html/2609.12541v4)

에이전트가 파이썬 클라이언트로 상단·손목 카메라 영상과 관절 상태를 읽고, 실행 후 목표 자세와의 오차를 확인했다.<br>
에이전트는 목표 이미지를 보고 실물 YAM 로봇팔로 블록 여섯 개를 쌓는 과제에서 10회 중 9회 성공했다.<br>
성공한 시행의 평균 소요 시간은 28.2분이었으며, 가장 오래 걸린 성공 사례는 55.0분이었다.<br>
**실험 적용** · 성공한 시행의 완료 시간과 전체 시행의 시간 초과 비율을 함께 보고한다.

[↑ 목록으로](#레퍼런스)

## 로봇팔 구조와 실물 검증

### 13. AnyBody

[AnyBody: A Benchmark Suite for Cross-Embodiment Manipulation](https://arxiv.org/abs/2505.14986)<br>
Meenal Parakh et al. · arXiv 2025 · [Table 1 · Fig. 8](https://arxiv.org/html/2505.14986v1)

시뮬레이션에서 링크 치수를 바꾸거나, 부품을 재조합하거나, 학습 때 제외한 로봇을 사용해 도달과 밀기 성능을 평가했다.<br>
여러 로봇으로 학습한 정책은 링크 길이와 폭이 다른 3자유도 Arm3에서도 높은 성능을 보였다.<br>
반면 학습에서 제외한 WidowX로 물체를 미는 Arms-push 과제에서는 여러 로봇으로 학습한 정책의 성공률이 0%였다.<br>
**실험 적용** · 링크 길이 변화에 대한 결과는 같은 구조의 팔이 공통으로 도달할 수 있는 영역에 한정해 해석한다.

### 14. EmbodiX

[EmbodiX: Robot morphology bridges task intent and robot-native action for embodied intelligence](https://arxiv.org/abs/2612.07456v2)<br>
Yunpeng Wang et al. · arXiv 2026 · [§2.4 · Fig. 5e](https://arxiv.org/html/2612.07456v2)

URDF 등 로봇 기술 파일에서 링크와 관절 구조를 읽어 제어 정책에 전달하는 인코더를 학습했다.<br>
추론할 때 로봇 구조를 정확히 알려 주면 성공률이 17.5%였고, 입력 수치에 ±30%의 변동을 주면 6.7%로 낮아졌다.<br>
구조 정보를 주지 않은 기준 조건은 4.0%였다. 이 수치는 학습된 인코더를 사용한 실험에서 나왔다.<br>
**실험 적용** · 역기구학 계산에는 항상 실제 링크 길이를 쓰고, 에이전트가 받는 설명에서만 치수 정보를 넣거나 뺀다.

### 15. Mirage

[Mirage: Cross-Embodiment Zero-Shot Policy Transfer with Cross-Painting](https://roboticsproceedings.org/rss20/p069.html)<br>
Lawrence Yunliang Chen et al. · RSS 2024 · [Appendix A · Tables I, VIII](https://arxiv.org/html/2402.19249v3)

카메라 영상 속 로봇을 학습 때 쓴 팔의 모습으로 바꾸고, 그리퍼 목표 자세를 맞춰 Franka에서 학습한 정책을 UR5에 옮겼다.<br>
별도 시뮬레이션에서 이동량을 보내고 바로 다음 동작으로 넘어가면, 절대 목표에 도달할 때까지 기다렸을 때보다 성능이 낮았다.<br>
이 실험은 좌표 표현과 대기 방식을 함께 바꿨기 때문에 각 요인의 영향을 분리하기 어렵다.<br>
**실험 적용** · 다음 관측을 요청하는 시점과 이동 완료 판정 기준을 상대·절대 명령에 똑같이 적용한다.

### 16. SIMPLER

[Evaluating Real-World Robot Manipulation Policies in Simulation](https://proceedings.mlr.press/v270/li25c.html)<br>
Xuanlin Li et al. · CoRL 2024 · PMLR 2025 · [Table I](https://arxiv.org/pdf/2405.05941#page=8)

시뮬레이터의 제어기 응답과 카메라 화면을 실물에 가깝게 맞춘 뒤, 같은 정책을 두 환경에서 평가했다.<br>
Google Robot의 세 과제군에서 정책 체크포인트 6개의 시뮬레이션·실물 성공률을 비교했다. 화면을 맞춘 조건의 평균 피어슨 상관계수는 0.924였다.<br>
상관계수가 높아도 두 환경의 성공률 자체에는 차이가 있을 수 있다.<br>
**실험 적용** · 같은 초기 배치끼리 짝지어 성공률 차이를 계산하고 시뮬레이션에서만 성공한 사례의 실패 원인을 확인한다.

[↑ 목록으로](#레퍼런스)
