---
title: "[Utils] FFmpeg 오디오·비디오 변환 명령어"
date: 2026-12-25 17:00:00 +0900
categories: [06. Utils and Media, Audio & Video Tools]
tags: [FFmpeg, Audio, Video, CLI, Cheatsheet]
math: true
toc: true
---

> **사용 환경**: Windows 명령 프롬프트(**CMD**) 기준. 변환할 파일들이 있는 폴더에서 주소창에 `cmd` 입력 후 실행해 아래 명령어를 그대로 붙여넣는다.

---

## 1. 일괄 변환 (폴더 내 모든 파일 한방에 변환)

모든 `.wav` 파일을 각각 `.m4a`로 한방에 변환 (고음질 320k AAC)
```bat
for %i in (*.wav) do ffmpeg -i "%i" -c:a aac -b:a 320k "%~ni.m4a"
```

모든 `.ts` 파일을 각각 `.aac`로 한방에 변환 (재인코딩 없이 무손실 초고속 추출)
```bat
for %i in (*.ts) do ffmpeg -i "%i" -vn -acodec copy "%~ni.aac"
```

모든 `.mp4` 파일을 각각 `.m4a`로 한방에 변환 (영상 제거 후 오디오만 추출)
```bat
for %i in (*.mp4) do ffmpeg -i "%i" -vn -c:a aac -b:a 320k "%~ni.m4a"
```

모든 `.m4a` 파일을 각각 `.wav`로 한방에 변환 (오디오 편집 및 AI 학습용 무압축 포맷)
```bat
for %i in (*.m4a) do ffmpeg -i "%i" "%~ni.wav"
```

---

## 2. 단일 파일 개별 변환

하나의 `.ts` 파일을 `.aac`로 개별 변환
```bat
ffmpeg -i "파일명.ts" -vn -acodec copy "파일명.aac"
```

하나의 `.mp4` 파일에서 오디오(`.m4a`)만 무손실 추출
```bat
ffmpeg -i "파일명.mp4" -vn -c:a copy "파일명.m4a"
```

하나의 `.wav` 파일을 `.m4a`로 개별 변환
```bat
ffmpeg -i "파일명.wav" -c:a aac -b:a 320k "파일명.m4a"
```
