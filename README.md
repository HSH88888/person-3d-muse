# person-3d

사람 3D 모델 뷰어입니다. 기본 모델은 다른 사람이 만든 고품질 모델을
라이선스를 확인하고 가져온 것이고, 기존 절차적 모델은 비교용 토글로 남겼습니다.
외부 라이브러리 없이 WebGL로 직접 렌더링합니다.

## 기본 모델 (고품질)

- **Microsoft Rocketbox** 아바타 `Female_Adult_08`
  (회색 반팔 티셔츠, 청바지, 긴 검은 머리, A포즈, 키 약 1.73m)
- 출처: https://github.com/microsoft/Microsoft-Rocketbox
- 라이선스: **MIT License, Copyright (c) 2020 Microsoft**
  (원문은 `LICENSE-ROCKETBOX.md`, 크레딧은 `CREDITS.md`)
- GLB 변환본: rocketbox-threejs v0.3.0 `mid` 등급
  (https://github.com/ch-bas/rocketbox-threejs, 변환 도구도 MIT)
- 변환 내용: meshopt 압축 해제, 스키닝 바인드 포즈 적용해 정적 메시로 변환,
  텍스처 WebP→JPEG/PNG, 노멀·러프니스 맵은 제외(베이스 컬러만 사용).
  표정 모프타깃(67개)과 뼈대는 정적 변환 과정에서 빠졌습니다.
- 파일: `model.glb` (1,575,288바이트, 정점 5,387개, 삼각형 8,276개,
  텍스처 3장 1024×1024 — 몸통/머리 JPEG, 머리카락 투명 PNG)
- `model-data.js`는 같은 GLB를 base64로 담은 파일로, `index.html`을
  파일로 직접 열어도(file://) 모델이 뜨게 하기 위한 것입니다.

## 절차적 모델 (비교용)

참고 사진(실사·애니 정면/측면/후면)을 기준으로 코드로 생성하는 모델입니다.
검은 포니테일, 흰 반팔 티셔츠, 흰 스니커즈, 바지 전환(청바지↔검은 레깅스),
포즈(A포즈/서기/걷기/팔 들기), OBJ 내보내기를 지원합니다.
재질(skin/hair/shirt/pants/shoes/eyes/lips)에 diffuse·roughness·metalness를
기록해 두어 나중에 조명을 얹을 수 있습니다.

## 조작

- 드래그: 회전 — **시야각 제한 없음.** 위아래·좌우 360° 자유롭게 돌릴 수 있고,
  정수리를 지나 뒤집어 발바닥까지 볼 수 있습니다(쿼터니언 트랙볼).
- 마우스 휠 / 핀치: 확대·축소(0.35 ~ 30)
- 오른쪽 드래그 / Shift+드래그 / 두 손가락 이동: 화면 이동(pan)
- 버튼: 모델 전환, 자동 회전, 와이어프레임, 시점 초기화
  (포즈·바지·OBJ 내보내기는 절차적 모델에서만)

## 검토한 다른 후보

- Quaternius Animated Women / Casual Female (CC0): 로우폴리 만화풍이라
  실사 Rocketbox보다 품질이 낮아 제외.
- Kenney Mini Characters Female A (CC0): 876 삼각형 미니 캐릭터라 제외.
- three.js 예제 Michelle.glb: Mixamo 약관 기반이라 재배포 라이선스가
  CC0/MIT처럼 명확하지 않아 제외.
- MakeHuman 계열(CC0 자산): 옷·머리 조합과 변환 과정이 길어 보류.

## 한계

- 기본 조명 하나(방향광+환경광)만 씁니다. 그림자·반사·노멀맵 조명은 다음 단계입니다.
- 고품질 모델은 정적 포즈(A포즈) 고정입니다. 애니메이션을 쓰려면
  원본 뼈대·모프타깃을 살린 로더가 필요합니다.
- 브라우저 실기기 확인은 아직입니다. 소프트웨어 렌더링 미리보기
  (`preview-rocketbox.png`)와 GLB 파싱 테스트로 검증했습니다.

## 실행

`index.html`과 `model-data.js`를 같은 폴더에 두고 브라우저로 열면 됩니다.
GitHub Pages에 올려도 그대로 동작합니다.
