---
title: "ORB vs SIFT vs SuperPoint + LightGlue in Stereo VO"
order: 1
date: "2026-12-02"
description: "feature 비교 실험: Handcrafted(ORB, SIFT) vs Learned(SuperPoint + LightGlue)"
---

## 교재: slambook-en

[slambook-en](https://github.com/gaoxiang12/slambook-en) (Gao Xiang, *14 Lectures on Visual SLAM*)을 따라 공부한다.

| 장 | 주제 |
|---|---|
| Ch2 | Introduction to SLAM (VO / 백엔드 / loop closure / mapping 구조) |
| Ch3 | 3D Rigid Body Motion (회전 행렬, rotation vector, quaternion) |
| Ch4 | Lie Group and Lie Algebra (+ 실습: ATE, RPE로 궤적 평가) |
| Ch5 | Cameras and Images (pinhole, **stereo**, RGB-D) |
| Ch6 | Nonlinear Optimization (Gauss-Newton, **LM**) |
| **Ch7** | **Visual Odometry: Part I** (ORB, 매칭, 2D-2D, **PnP**, ICP) |
| Ch8 | Visual Odometry: Part II (optical flow, direct method) |
| Ch9 | Filters and Optimization Part I (EKF, **bundle adjustment**) |
| Ch10 | Filters and Optimization Part II (sliding window, pose graph) |
| Ch11 | Loop Closure (Bag of Words) |
| Ch12 | Dense Reconstruction |
| Ch13 | Practice: Stereo Visual Odometry (**KITTI**) |
| Ch14 | Discussions and Outlook (ORB-SLAM 등) |

### 이번 주차에 한 것

- Ch7의 feature method로 **stereo VO를 KITTI에서 구현**했다: StereoSGBM depth (Ch5) → feature 검출·매칭 (Ch7) → PnP + RANSAC (Ch7) → LM 정제 (Ch6)
- **feature 단계만** ORB, SIFT, SuperPoint + LightGlue로 바꿔 Handcrafted feature와 Learned feature를 비교했다.
- ATE·RPE (Ch4)와 KITTI 공식 지표(t_rel, r_rel)로 평가하고, 회전 오차를 rotation vector로 바꿔 축별로 분석했다 (Ch3–4).

<br>

---

## 1. Visual Odometry

**Odometry**는 시간에 따라 위치가 얼마나 바뀌었는지 추정하는 것이고, **Visual Odometry(VO)** 는 이를 연속된 영상으로 하는 것이다. 

VO 알고리즘은 크게 **Feature Method**와 Direct Method으로 나뉘는데, feature method는 안정적이며 조명 변화나 동적 객체에 둔감하여 현재까지도 주류 방식으로 사용된다.

### - Feature Method

컴퓨터에게 이미지는 밝기와 색상을 나타내는 숫자로 구성된 행렬일 뿐이다. 픽셀 수준에서 직접 움직임을 계산하는 것은 어렵기 때문에, 이미지에서 대표적인 **feature** 을 추출하여 이를 기반으로 카메라 pose와 점들의 3D 위치를 추정하는 방식이 효율적이다.

Feature는 **keypoint**와 **descriptor** 두 부분으로 구성된다.

- **Keypoint**: 이미지 상의 2D 위치 (x, y). 경우에 따라 방향이나 크기 정보를 포함하기도 한다.
- **Descriptor**: keypoint 주변 픽셀의 정보를 설명하는 벡터. 외관이 비슷한 특징점들은 descriptor 벡터 간의 거리가 가깝도록 설계된다.

VO에서 feature는 프레임 i와 i+1에서 **같은 점을 찾아 짝지어 주는 역할**을 한다. 이 match에 depth를 붙여 3D-2D 대응을 만들고, PnP로 카메라 움직임을 구한다. 그래서 match가 틀리면 pose도 틀린다.

<br>

---

## 2. Feature 선택: Handcrafted feature와 Learned feature

Ch7은 **ORB**를 중심으로 설명하고 실습하며, SIFT는 대표적인 Handcrafted feature로 함께 소개한다. 둘 다 사람이 규칙(corner 조건, gradient histogram)을 직접 설계한 feature다. 최근에는 이 규칙 자체를 데이터로 학습하는 **Learned feature**가 많이 쓰인다는 것을 알게 되었다. 이 Learned feature가 VO에서도 Handcrafted feature보다 나은지 궁금해서, 그중 **SuperPoint + LightGlue**를 골라 비교했다. 

| | ORB가 주로 쓰이는 곳 | Learned features가 주로 쓰이는 곳 |
|---|---|---|
| 예시 | ORB-SLAM 같은 실시간 SLAM, 로봇, 드론 | SfM(COLMAP 등 3D 복원), visual localization, image matching |
| 조건 | CPU나 임베디드에서 매 프레임 바로 처리해야 함 | GPU가 있고 시간 제한이 약함(offline) |
| 우선순위 | 속도, 가벼움 | 정확도, 어려운 장면(시점·조명 변화가 큰 영상 쌍)에서의 강인함 |

<br>

### - ORB (Oriented FAST and Rotated BRIEF)

- **Keypoint의 위치**: FAST로 corner를 찾는다. 픽셀 주변 반지름 3의 원 위 16개 픽셀 중 연속 9개 이상이 중심보다 threshold 이상 밝거나 어두우면 corner로 본다. 밝기 비교만 하므로 매우 빠르다. FAST 자체에는 방향과 scale 정보가 없어서, ORB는 image pyramid와 Harris score, intensity centroid로 이를 보완한다.
- **Keypoint의 방향**: patch 밝기의 무게중심(intensity centroid) 방향을 주된 방향으로 잡아 rotation invariance을 얻는다.
- **Descriptor**: rBRIEF. 픽셀 쌍의 밝기를 비교한 결과를 0/1로 적은 256 bit binary descriptor.
- **매칭**: Hamming distance. XOR + popcount라서 매우 빠르다.

→ 밝기 비교만으로 feature를 찾고 0/1 descriptor로 비교해서 매우 빠르지만, descriptor가 단순해 비슷한 무늬가 많으면 match가 틀리기 쉽다.

<br>

### - SIFT (Scale-Invariant Feature Transform)

- **Keypoint의 위치**: 여러 scale로 blur한 영상의 차이(DoG, Difference of Gaussians)에서 극값을 찾는다. → scale invariance
- **Keypoint의 방향**: 주변 gradient 방향의 histogram에서 가장 큰 방향을 주 방향으로 잡는다. → rotation invariance
- **Descriptor**: 주변을 4×4 칸으로 나누고 칸마다 8방향 gradient histogram → 128차원 float descriptor.
- **매칭**: L2 distance + Lowe ratio test 

→ 여러 단계로 blur한 이미지에서 feature를 찾아, 물체 크기가 달라져도 같은 점을 잡는다(scale invariance). 계산이 많아 느리지만, descriptor가 정교해서 match가 정확하다.

<br>

### - SuperPoint + LightGlue

**SuperPoint** (학습 기반 detector + descriptor)

- 하나의 CNN encoder를 공유하고, 두 head가 **keypoint heatmap**과 **256차원 descriptor**를 한 번의 forward로 함께 출력한다.
- 정답 keypoint 라벨 없이 self-supervised로 학습한다. 

**LightGlue** (학습 기반 matcher)

- 두 이미지의 keypoint를 transformer에 넣어 **self-attention(같은 이미지 안)과 cross-attention(두 이미지 사이)**을 반복하며 match를 예측한다.
- 쉬운 이미지 쌍은 layer를 일찍 멈추고 match 가능성이 없는 점은 중간에 버려서(adaptive depth, point pruning) SuperGlue보다 빠르다.

→ feature와 match를 사람이 정한 규칙 대신 데이터로 학습해서 조명 변화나 어려운 장면에 강하지만, 신경망이라 계산이 무거워 빠르게 돌리려면 GPU가 필요하다.

<br>

| | ORB | SIFT | SuperPoint + LightGlue |
|---|---|---|---|
| 종류 | Handcrafted | Handcrafted | Learned |
| descriptor | 256 bit binary | 128차원 float | 256차원 float |
| matching | Hamming + ratio test | L2 + ratio test | transformer (attention) |

<br>

**Descriptor 비교해보자.** (descriptor는 feature 주변이 어떻게 생겼는지를 벡터로 요약한 것.)

- ORB: 256개의 0/1 → 0110100111... 

descriptor 비교가 비트 연산 한 번으로 끝나서 매우 빠르지만, 정보가 단순.
- SIFT: 128개의 실수 → [0.12, 0.03, 0.47, ...]

주변을 16칸으로 나누고 칸마다 밝기가 변하는 방향을 세어, 128개의 실수로 된 vector 생성. 정교하지만, 계산이 많아 ORB보다 느림.
- SuperPoint: 256개의 실수

CNN이 어디가 좋은 feature이고 어떻게 descriptor를 만들지를 학습함. GPU 필요.

<br>

---

## Handcrafted features vs Learned features

### 전체 결과

**4개 시퀀스 평균**

| Feature | t_rel (%) | r_rel (°/100m) | ATE (m) | 검출+매칭 (ms) |
|---|---|---|---|---|
| ORB | 2.05 | 0.97 | 11.96 | **22.1** |
| SIFT | **1.89** | **0.96** | **10.50** | 88.1 |
| SuperPoint + LightGlue | 2.26 | 1.05 | 13.20 | |

- **t_rel (%)**: KITTI 공식 지표. 100, 200, …, 800 m 구간마다 추정 경로와 GT를 비교해, 이동 거리 대비 위치 오차를 %로 낸 평균. 2%면 100 m 갈 때 약 2 m 틀린다는 뜻이다.
- **r_rel (°/100m)**: 같은 구간에서의 회전 오차를 100 m당 각도로 낸 평균.
- **ATE (m)**: Absolute Trajectory Error. 추정 경로 전체를 GT에 맞춰 정렬한 뒤, 프레임마다 위치 차이의 RMSE. 전체 경로가 얼마나 어긋났는지를 본다.
- **검출+매칭 (ms)**: 프레임 한 쌍에서 feature를 검출하고 매칭하는 데 걸린 평균 시간.

<br>

### handcrafted features와 learned features 비교해보자

| 관점 | 결과 |
|---|---|
| 누적 정확도 (t_rel, r_rel, ATE) | SIFT > ORB > SuperPoint |
| 프레임 단위 정확도 (RPE) | SIFT > SuperPoint > ORB. 프레임 하나만 보면 SuperPoint가 ORB보다 덜 틀린다. |
| 오차의 방향 | SuperPoint는 yaw(좌우 방향)가 한쪽으로 더 치우치지만, 기울기·높이는 셋 중 가장 정확하다. |
| scale | 세 방법이 거의 같다. feature보다 공통 단계(depth)의 영향이 크다. |
| 3D map 품질 | 00·08에서 Chamfer는 SuperPoint가 1위. 기울기가 정확한 덕분일 수 있다 (가설). |

확인 결과, SuperPoint는 매 프레임 ORB보다 덜 틀리는데, **길게 쌓이면 ORB보다 더 틀린다.** 4개 시퀀스 전부에서 그랬다.

| Feature | RPE 순위 (프레임 단위) | t_rel 순위 (100~800 m 누적) |
|---|---|---|
| SIFT | 1위 (4/4 시퀀스) | 1위 (4/4) |
| SuperPoint | **2위** (4/4) | **3위** (4/4) |
| ORB | 3위 (4/4) | 2위 (4/4) |

- **RPE (Relative Pose Error)**: 이웃한 두 프레임(i-1 → i) 사이의 상대 움직임을 GT와 비교한 오차. 프레임 하나하나를 얼마나 정확하게 추정했는지를 본다. t_rel과 달리 오차가 쌓이지 않은 상태를 본다.

<br>

### 방향이 오차를 만들어낸건가

프레임 오차를 $e_t$ 라고 하고, 평균(bias) $\mu$ 와 흔들림(표준편차) $\sigma$ 로 나눠 보자.

$$
e_t = \mu + \epsilon_t, \qquad \epsilon_t \sim (0, \sigma^2)
$$

N 프레임 동안 쌓인 오차는

$$
\sum_{t=1}^{N} e_t = \underbrace{N\mu}_{\text{bias: N에 비례}} + \underbrace{\sum \epsilon_t}_{\text{random: }\sqrt{N}\text{에 비례}}
$$

- 무작위로 흔들리는 부분은 +와 -가 서로 상쇄되어 $\sqrt{N}$ 으로 천천히 커진다.
- 한쪽으로 치우친 부분은 상쇄되지 않고 $N$ 으로 그대로 커진다.

RPE는 $|e_t|$ 의 평균이라 **부호를 버린다.** 그래서 $\sigma$ 가 작으면 RPE는 작게 나온다. 하지만 t_rel은 누적값이라 $\mu$ 가 지배한다.

→ **가설: SuperPoint는 $\sigma$ 는 작지만 $\mu$ 가 크다.**

<br>

### 확인해보자

`frame_errors.csv`에는 오차의 **크기**만 있고 **방향(+/-)** 은 없다. 그래서 `poses.txt`(추정)와 GT pose로 프레임마다의 움직임을 다시 계산해, 오차가 어느 쪽으로 났는지까지 기록했다.

- **scale**: 추정 이동 거리 / GT 이동 거리. 1보다 작으면 실제보다 짧게, 크면 길게 갔다고 추정한 것이다.
- **축별 회전 오차**: 추정 회전과 GT 회전의 차이($E = R_{gt}^\top R_{est}$)를 rotation vector로 바꾸면 축마다 몇 도 틀렸는지 나온다.
  - pitch: 앞뒤로 숙이는 회전 (카메라 x축)
  - yaw: 좌우로 도는 회전 (카메라 y축)
  - roll: 옆으로 기우는 회전 (카메라 z축)
  - tilt(pitch + roll): 차가 얼마나 기울어 있나. 언덕에서 앞이 들리거나(pitch), 한쪽 바퀴가 턱에 올라 옆으로 기우는 것(roll)

<br>

**주의할 점**

처음에는 프레임마다의 오차를 축별로 그냥 더했다. 그랬더니 pitch 오차가 20° 넘게 나왔는데, 실제로 마지막 프레임에서 차가 기울어진 정도(tilt 오차)는 1~6°뿐이었다.

원인은? **카메라가 차와 함께 돌기 때문**

- 차가 북쪽으로 가면서 "앞으로 1° 숙였다"고 잘못 추정했다고 하자.
- 차가 유턴해서 남쪽으로 가면서 또 "앞으로 1° 숙였다"고 추정했다.
- 카메라 기준으로는 둘 다 "앞으로 숙임"이라 1° + 1° = 2°가 된다.
- 하지만 world frame 기준으로는 한 번은 북쪽으로, 한 번은 남쪽으로 숙인 것이라 서로 상쇄되어 실제 기울어짐은 거의 0°다.

yaw(좌우)는 다르다. yaw는 늘 **vertical axis을 중심으로 좌우로 도는 것**이라, 차가 어느 방향을 보든 의미가 같다. 그래서 더해도 된다. 

→ 그래서 **yaw는 더해서 보고**, tilt는 더하는 대신 **마지막에 추정 vertical axis가 GT vertical axis에서 몇 도 기울었는지**와 **height 오차**로 따로 봤다.

<br>

### 실험 결과

- **yaw**

시퀀스가 끝났을 때의 진행 방향 오차 (°, 음수 = 실제보다 왼쪽으로 더 틀어졌다고 추정)

| 시퀀스 | ORB | SIFT | SuperPoint |
|---|---|---|---|
| 00 | -18.6 | -20.5 | **-29.8** |
| 05 | -7.0 | -11.5 | **-14.5** |
| 07 | -4.3 | -7.5 | **-9.0** |
| 08 | -6.1 | -3.2 | **-11.5** |

프레임당 yaw 오차의 평균 μ와 표준편차 σ (mdeg/frame, 1 mdeg = 0.001°)

| 시퀀스 | SIFT μ / σ | SuperPoint μ / σ |
|---|---|---|
| 00 | -4.80 / 93.6 | **-6.66** / 94.7 |
| 05 | -4.22 / 28.2 | **-5.28** / 31.3 |
| 07 | -6.88 / 21.4 | **-8.30** / 30.1 |
| 08 | -0.84 / 17.2 | **-2.84** / 23.0 |

- **4개 시퀀스 모두 SuperPoint의 방향 오차가 가장 크다.**
- 프레임당 평균은 0.001~0.002° 차이로 아주 작다. 그런데 4,000 프레임이 쌓이면 최대 10° 가까운 차이가 된다.

<br>

- **scale** 

| 시퀀스 | ORB | SIFT | SuperPoint |
|---|---|---|---|
| 00 | 0.9935 | 0.9962 | 0.9964 |
| 05 | 1.0104 | 1.0067 | 1.0065 |
| 07 | 1.0047 | 1.0025 | 1.0048 |
| 08 | 0.9985 | 1.0007 | 1.0013 |

(전체 추정 이동 거리 / GT 이동 거리)

- SIFT와 SuperPoint는 거의 같다.
- 00은 짧게, 05는 길게 추정하는데 **세 방법 모두 같은 방향**이다. feature의 문제가 아닌 거로 예상된다.

<br>

- **tilt, height**

| 시퀀스 | 평균 tilt 오차 (°): ORB / SIFT / SuperPoint | 최대 height 오차 (m): ORB / SIFT / SuperPoint |
|---|---|---|
| 00 | 12.50 / 5.18 / **1.69** | 90.8 / 52.6 / **21.5** |
| 05 | 4.90 / 1.55 / **1.38** | 35.1 / 10.0 / **8.3** |
| 07 | 1.31 / 1.33 / **1.21** | 8.4 / **3.1** / 4.8 |
| 08 | 3.46 / 2.51 / **1.80** | 38.4 / 18.4 / **16.9** |

- **tilt 오차**: 추정한 차의 위쪽 방향과 실제 위쪽 방향 사이의 각도 (앞뒤 pitch + 옆 roll). 모든 프레임의 평균.
- **height 오차**: 추정 위치와 GT 위치의 위아래 차이 중 최댓값. tilt가 틀리면 trajectory가 하늘로 뜨거나 땅으로 꺼져서 생긴다.

SuperPoint는 **좌우 회전(yaw)은 많이 틀리지만, 차가 기운 정도(tilt)는 가장 잘 잡는다.**

<br>

### 정리

- **SuperPoint + LightGlue가 RPE 2위, t_rel 3위인 이유: yaw 오차가 한쪽(왼쪽)으로 치우쳐 있어서 상쇄되지 않고 쌓인다.**
- scale bias는 세 방법 공통이고, 기울기는 오히려 SuperPoint가 가장 좋다.
- 회전 오차를 축별로 누적할 때는 **카메라 축이 차와 같이 돈다**는 걸 주의해야 한다. yaw만 누적합이 의미 있다.

<br>

---

### 직접 확인해보자

**시퀀스 00 전체: ORB vs SuperPoint**

- 파일: results/00/orb/map/map_est.ply, results/00/superpoint/map/map_est.ply, 기준은 results/00/orb/map/map_gt.ply
- 옆에서 보기 (tilt): ORB 맵은 크게 기울어져 하늘로 뜬다. 최대 높이 오차는 ORB 90.8 m, SIFT 52.6 m, SuperPoint 21.5 m. SuperPoint가 GT처럼 평평하게 나오는 모습을 통해 실험으로 확인한 tilt는 SuperPoint가 가장 정확하다는 걸 확인 가능.
- 출발점 = 도착점 (프레임 0 ↔ 4447, 원점 근처):

| | 수평 어긋남 | 수직 어긋남 |
|---|---|---|
| ORB | 62.7 m | 81.0 m |
| SIFT | 72.2 m | 45.8 m |
| SuperPoint | 108.5 m | 17.4 m |

ORB는 위아래로, SuperPoint는 옆으로 갈라진다. 이를 통해 yaw(좌우)는 SuperPoint가 가장 나쁘고 tilt는 가장 좋다는 걸 확인할 수 있다.

- 실제 사진으로 보기: 00 시퀀스에서 orb 600~650 프레임을 보면 됌. 해당 프레임에서는 roll 오차가 쌓이고 이 roll이 높이 오차로 바뀌는 건 그 뒤에 차가 회전할 때이다.

<br>

### 배경지식

- KITTI 카메라 좌표계: x 오른쪽, y 아래, z 앞
- pitch = x축 회전 $\omega_x$, yaw = y축 회전 $\omega_y$, roll = z축 회전 $\omega_z$
- 정규화 이미지 좌표: $u = X/Z,\; v = Y/Z$ (u<0 → 이미지 왼쪽)

- pitch(고개를 끄덕임): 화면 속 모든 점이 같이 위나 아래로 움직임
- ty(몸 전체가 위아래로 이동): 모든 점이 같이 위나 아래로 움직임.
- roll(고개를 옆으로 갸웃): 시소처럼 왼쪽 점이 올라가면 오른쪽 점은 내려감.

<br>

### 왜 roll 오차가 쌓였지?

- 점이 좌우 양쪽에 있으면: 왼쪽 점(x<0)과 오른쪽 점(x>0)이 반대 방향으로 움직이니 roll로 구별 가능, 모든 점을 같이 올리는 pitch나 ty와 쉽게 구분 가능. 쉽게 말해 왼쪽은 올라가고 오른쪽은 내려간다면 roll이고, 양쪽이 같이 올라간다면 pitch나 ty이니까. 


- 점이 왼쪽에만 있으면 (600~650의 상황): 왼쪽 끝이 올라갔다는 건 보이지만, 이게 시소가 기울어진건지(roll) 전체가 올라간건지(pitch, ty) PnP는 구별할 수 없음. 이때 생기는 작은 오차들이 50프레임 동안 쌓이게 됌. 

<br>

**수식으로 보자. 점이 왼쪽에만 있으면 (600~650):** $u_i \approx \bar u$이므로

$$\text{roll 열} \approx \bar u\,\mathbf{1} \;\parallel\; \text{pitch 열} \approx -\mathbf{1} \;\parallel\; t_y \text{ 열}$$

roll에서 구분 가능한 성분은 $u_i - \bar u$뿐이라서

$$\mathrm{Var}(\hat\omega_z) \approx \frac{\sigma^2}{N\,\sigma_u^2}$$

$\sigma_u$가 0.3 → 0.05로 줄면 roll 분산은 36배.

<br>

### roll 오차가 왜 height 오차로 이어지지?

roll은 진행 방향(카메라 z축)을 축으로 한 회전이다. roll이 θ만큼 틀어지면 위쪽 축은 옆으로 기울지만, 진행 방향 벡터는 그대로. 그래서 직진하는 동안에는 높이 변화가 거의 일어나지 않는다. 

쉽게 말해, roll이 θ만큼 틀어졌다는 건 VO가 기울어진 비탈 위에 서 있다고 믿고 있다는 것. 직전할 때는 등고선을 따라 걷는 걸 생각하면 roll 오차가 있어도 height 오차가 발생하지 않음.

만약 이후 회전을 하게 된다면? 차가 기울어진 위쪽 축을 중심으로 ψ만큼 돌면, 진행 방향에 수직 성분이 약 sin θ · sin ψ만큼 생긴다. 90° 돌면 앞에서 쌓인 roll이 통째로 pitch처럼 작동해서, 차가 앞으로 갈수록 오르막을 타는 것처럼 높이가 올라가게 된다.

쉽게 말해, 90° 회전하게 되면 등고선을 따라 걷는 게 아니라 꼭대기를 따라 걷게 된다. 즉, 앞으로 갈수록 높이가 계속 올라감.

**yaw ψ 회전 후:** 기울어진 위쪽 축을 중심으로 회전하므로 $\hat R(\psi) = R_z(\theta)\, R_y(\psi)$

$$\frac{dh}{ds} = -\sin\theta\,\sin\psi$$

- ψ = 0°: 0 (직진하면 문제없음)
- ψ = 90°: $-\sin\theta$ (roll 오차 전체가 경사처럼 작동)

**pitch 오차로 바뀌는 이유**

$$\text{roll 오차} = \theta\cos\psi,\qquad \text{pitch 오차} = -\theta\sin\psi$$

<br>

---

## 이어서 공부할 내용

### - slambook-en

|  | 공부할 부분 | 확인하고 싶은 것 |
|---|---|---|
| Ch9–10 | 지금 pipeline에 local BA / sliding window 추가 | 이번에 본 yaw bias가 BA로 줄어드는지 |
| Ch11 | ORB + Bag of Words로 loop closure 추가 | drift가 얼마나 줄어드는지, ORB binary descriptor의 장점 |
| Ch13 | 교재의 KITTI stereo VO (optical flow 추적 + sliding window BA) 구현 | 지금의 feature 매칭 + PnP 방식과 비교 |
| Ch8 | optical flow / direct method | feature method와 정확도·속도 비교 |
| Ch12 | dense reconstruction | 기울기 오차와 map 품질의 관계 |

<br>

### - 그 다음으로 LiDAR

이번 실험에서 feature를 바꿔도 **세 방법 모두 같은 방향으로 남는 오차**가 있었다. yaw는 모두 왼쪽으로 치우쳤고, scale도 00은 짧게, 05는 길게 추정하는 경향이 세 방법에서 같았다. feature가 아니라 공통 단계, 특히 **StereoSGBM depth**를 의심할 만하다. 스테레오 depth는 거리가 멀수록 부정확해지고, 결국 카메라만으로는 이 문제를 피하기 어렵다.

| | VO (카메라) | LO (LiDAR odometry) |
|---|---|---|
| 강점 | 프레임률이 높다, 텍스처가 풍부하다 | depth가 정확하다, 조명에 강하다 |
| 약점 | 조명에 약하다, feature가 없으면 실패한다, 먼 점의 depth가 부정확하다 | 스캔 중에 차가 움직여 점이 왜곡된다(motion distortion), 복도처럼 구조가 단순하면 scan matching이 실패한다 |

VO와 LO를 합친 Zhang & Singh의 **V-LOAM**(ICRA 2015)은 VO를 높은 주기(60 Hz)로 돌려 움직임을 추정하고, 그 움직임으로 LiDAR 	point cloud의 왜곡을 보정한 뒤, 낮은 주기(1 Hz)의 LiDAR odometry(ICP 기반 scan matching)로 pose를 다시 다듬는다. 이때 LiDAR 	point cloud이 영상 feature에 depth를 주는 역할도 한다.

LiDAR를 공부할 때는 [slam-in-ad-en](https://github.com/gaoxiang12/slam-in-ad-en)을 통해 공부할 예정.
