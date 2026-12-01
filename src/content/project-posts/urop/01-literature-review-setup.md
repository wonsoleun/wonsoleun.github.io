---
title: "week 1: Literature Review"
order: 1
date: "2026-11-30"
description: "VAE, DDPM, Diffusion Policy 논문 리뷰"
---

## 1주차: 이론적 배경 지식 쌓기

1. VAE
2. DDPM 
3. Diffusion Policy

VAE, DDPM은 post 목록 참고.

### Diffusion Policy



<br>

---

## 2주차 할 일: 연구실 PC 설정

### 1. GPU 확인

```bash
nvidia-smi  
```

### 2. Python 환경 

```bash
# Miniconda 설치 후
conda create -y -n lerobot python=3.12
conda activate lerobot
conda install ffmpeg -c conda-forge
pip install 'lerobot[pusht]'
python -c "import torch; print(torch.__version__, torch.version.cuda, torch.cuda.is_available())"
```

- 마지막 줄 출력이 `True`로 끝나면 GPU를 쓸 수 있다.
- WSL2라면 `pip install evdev`를 추가로 설치한다.

### 3. 코드 관리 

- `git config`로 이름 · 이메일 설정, SSH key를 GitHub에 등록
- 연구용 **private** repo 만들고 clone
- LeRobot 버전 기록: `pip show lerobot`, 소스 설치라면 `git rev-parse HEAD`. 실험 기간에는 업데이트하지 않는다.
- `conda env export > environment.yml`, `pip freeze > requirements.txt`를 repo에 저장

### 4. 동작 확인 

- `tmux` 설치. 접속이 끊겨도 학습이 계속 돌아간다.
- `lerobot/pusht_keypoints` 데이터셋을 받아 `meta/info.json`의 `codebase_version`과 에피소드 수(206개) 확인
- 확인한 값을 `experiment_setup.md`의 "(확인 예정)" 칸에 채우기

### 5. 공개 checkpoint 평가와 1k step 학습 시간 측정

```bash
# 공개 checkpoint 평가 (짧게 10 에피소드)
lerobot-eval \
  --policy.path=lerobot/diffusion_pusht_keypoints \
  --env.type=pusht \
  --env.obs_type=environment_state_agent_pos \
  --eval.n_episodes=10 \
  --eval.batch_size=10

# 1k step 학습 시간 측정
time lerobot-train \
  --policy.type=diffusion \
  --dataset.repo_id=lerobot/pusht_keypoints \
  --env.type=pusht \
  --env.obs_type=environment_state_agent_pos \
  --steps=1000 \
  --batch_size=64 \
  --eval_freq=0 \
  --policy.push_to_hub=false \
  --output_dir=outputs/train/timing_1k
```

- 명령 이름과 옵션은 LeRobot 버전마다 다르다. 실행 전에 `lerobot-eval --help`, `lerobot-train --help`로 확인한다.
- 공개 checkpoint `lerobot/diffusion_pusht_keypoints`는 예전 형식(`config.yaml`)으로 올라가 있어 현재 LeRobot에서 바로 안 불러질 수 있다. 안 되면 오류 메시지를 기록하고 1k step 측정을 먼저 진행한다.
- 기록할 것: 평가 success rate · 평균 max overlap(10 에피소드라 참고용), 1k step 소요 시간, GPU 메모리 사용량(`nvidia-smi`)
- 1k step 시간으로 전체 실험 시간을 계산한다: (1k step 시간) × (step 수 / 1000) × 18회