# GENESIS MAGMA — "AWAKEN THE SILENCE"

**AI 기반 브랜드 광고 · 핵심 요약**
B1-2 GenAI 기초 2 : 멀티모달 콘텐츠 제작 | 2026-08-04

> 가장 고요한 어둠 속에서, 가장 뜨거운 것이 깨어난다.

## ▶ 완성 영상 보기

[<img src="04_작업_파일/youtube_thumb.jpg" width="420">](https://youtu.be/fEj-V3kRu1A)

**https://youtu.be/fEj-V3kRu1A**

---

## 산출물 & 폴더 구조

```text
B1-2/
├── GM_Storyboard_GenesisMagma.pdf              ← 제출 ① 스토리보드 문서 (A4 11p)
├── GM_AwakenTheSilence_16x9_1080p30_v01.mp4    ← 제출 ② 광고 영상 (9.8초)
├── README.md                                   ← 제출 ③ 핵심 요약 (본 문서)
│
├── 01_이미지_소스/    1.png ~ 5.jpg          씬별 키비주얼 5장
├── 02_오디오_소스/    *.mp3                  내레이션 2컷
├── 03_추가_버전/      ..._9x16_720x1280...   숏폼용 세로 비율 버전
└── 04_작업_파일/      *.html, *.jpg, 과제미션.md   PDF 원본 소스 · 썸네일 · 과제 명세
```

**씬별 상세 필드와 영상 프롬프트 전문은 [스토리보드 PDF](GM_Storyboard_GenesisMagma.pdf)에 있다.** 본 문서는 기획의 핵심만 정리한다.

---

## 한눈에 보기 — 5씬 / 9.8초

| 씬 | 프레임 | 구간 · 단계 | 목표 메시지 |
|---|---|---|---|
| **S1**<br>잠식 | <img src="01_이미지_소스/1.png" width="230"> | 0.0–2.0s<br>**起** | 가장 조용한 브랜드가, 가장 뜨거운 것을 품고 잠들어 있다 |
| **S2**<br>각성 | <img src="01_이미지_소스/2.jpg" width="230"> | 2.0–3.6s<br>**承** | 형태가 드러나는 순간, 이미 열이 오르고 있다 |
| **S3**<br>점화 | <img src="01_이미지_소스/3.jpg" width="230"> | 3.6–5.3s<br>**轉** | 억눌려 있던 것이 한 번에 해방된다 |
| **S4**<br>지배 | <img src="01_이미지_소스/4.jpg" width="230"> | 5.3–6.8s<br>**結①** | 속도가 아니라 완벽한 통제. 그리고 다시 어둠으로 |
| **S5**<br>각인 | <img src="01_이미지_소스/5.jpg" width="230"> | 6.8–9.8s<br>**結②** | 다시 고요해졌지만, 이 차는 이제 열을 머금고 있다 |

첫 씬과 마지막 씬은 **동일한 암전 정면 구도**로 수미상관을 이룬다. 브랜드 인지 장치(브랜드명 · 슬로건 · 내레이션)는 마지막 **3.0초 구간**에 배치했다.

**내레이션** — S5에만 배치. VO① `"GENESIS MAGMA"` / VO② `"AWAKEN THE SILENCE"`. S1~S4는 의도적 무음(BGM만)으로 임팩트의 낙차를 만든다.

---

## 브랜드 아이덴티티 & 캠페인

| 항목 | 내용 |
|---|---|
| **브랜드** | **GENESIS MAGMA** — 제네시스의 고성능 서브 브랜드 |
| **타겟** | 30~45세, 프리미엄 퍼포먼스카 실구매 검토층. 포르쉐 911 · AMG GT · BMW M 오너 중 **브랜드 스위처** — "성능은 원하지만 과시적인 디자인은 원하지 않는" 층 |
| **톤앤매너** | 다크 럭셔리 시네마틱 · 절제된 여백 · 열(熱)의 미학<br>순흑 배경 위 마그마 오렌지 단색, 중간톤 배제 / 컷 수 최소화 / 대사 최소 / 침묵 → 임팩트 → 침묵 |
| **USP** | **"가장 조용한 럭셔리 브랜드가 가진, 가장 뜨거운 심장."**<br>제네시스의 '여백의 미'와 '역동적 우아함'을 훼손하지 않은 채 서킷에서 검증된 성능을 담는다. 경쟁 브랜드가 **공격성**으로 성능을 말할 때, Magma는 **고요함과의 낙차**로 성능을 말한다. |
| **광고 목적** | **인지(Awareness)** — 'Magma = 제네시스의 고성능 라인'이라는 브랜드 등식을 10초 안에 각인 |
| **핵심 메시지** | **"가장 고요한 어둠 속에서, 가장 뜨거운 것이 깨어난다."** |
| **슬로건** | **AWAKEN THE SILENCE** · 고요를 깨우다 |

---

## 사용 도구

| 역할 | 도구 | 선정 이유 |
|---|---|---|
| **텍스트 · 기획** | **Claude Opus 5** (Anthropic) | 브랜드 정의 · 서사 설계 · 카피, 그리고 **전 씬 프롬프트 원문 작성**. 이미지 프롬프트는 "무엇을 넣을지"보다 **"무엇을 금지할지"를 정확히 쓰는 일**이 성패를 가르는데, 긴 제약 목록을 모순 없이 유지하며 씬마다 변주하는 작업에 적합했다 |
| **이미지 생성** | **Google Gemini** — Nano Banana Pro | **참조 이미지 다중 입력**이 가능해, 레퍼런스 사진과 동일한 차량을 5개 씬 전체에 유지하는 데 결정적이었다 |
| **비디오 변환** | **Google Veo 3.1** | 확정 키비주얼을 **시작 프레임으로 고정**하는 Image-to-Video. 시작 프레임을 못 박으면 차량 형태가 재설계될 여지가 사라진다 |
| **배경음악** | **Google Flow Music** (Lyria 3 Pro) | "암전 → 임팩트 → 정적" 구조를 텍스트로 지시. 10초 광고는 음악이 컷 편집의 기준선이라 **임팩트 지점 통제력**이 최우선 기준이었다 |
| **내레이션** | **ElevenLabs** Multilingual v2 | 클로징 영문 VO 2컷. 호흡 · 속도 파라미터로 절제된 저음 톤을 수치 고정 |
| **통합 편집** | **CapCut Video Editor** | 컷 편집 · 자막 · 오디오 레벨 · H.264/AAC 인코딩. **AI 생성물의 조립에만** 사용 |

**대체 도구** (대기열 · 플랜 제한 대비) — **이미지** FLUX.1 [schnell] · Leonardo.ai ｜ **비디오** Runway Gen-4 · LTX-Video ｜ **오디오** Udio · Stable Audio Open

---

## 차량 동일성 유지 전략

이 과제에서 가장 잘 깨지는 지점은 **씬마다 차가 다른 차가 되는 것**이다. 프롬프트를 씬마다 바뀌는 부분(`[SCENE]` · `[CAMERA]`)과 전 씬 공통 부분(블록 A · C · D)으로 나누고, **공통 부분을 5개 씬 모두에 원문 그대로 재삽입**했다. 여기에 레퍼런스 사진 3장을 전 씬에 함께 입력했다.

| 고정 항목 | 내용 |
|---|---|
| 참조 이미지 | 정면 3/4 주행 · 정면 암전 · 측면 3/4 — **3장 고정**. S2부터는 확정된 S1 결과물을 추가 |
| 컬러 앵커 | 근사 HEX(`#EE4B1E`–`#F4581F`) + 비유(molten-lava orange) + 배제(NOT candy red / NOT amber yellow) **3중 기술** |
| 램프 시그니처 | "한쪽당 정확히 2줄, 각 8–10mm, 바깥으로 갈수록 바늘 끝처럼 가늘어짐" — 개수 · 형태 · 두께를 절대값으로 지정 |
| 화면비 | 16:9 전 씬 고정 |

### 블록 A — 차량 사양 고정

```text
SUBJECT (identical in every frame - do not restyle, do not redesign):
one single low-slung two-seat mid-engine hyper-GT concept car, the GENESIS MAGMA GT.
- PROPORTION: extremely low nose almost touching the ground; long dome-shaped hood with a raised
  central power dome; cab-forward greenhouse pushed toward the front axle; long muscular rear
  deck; wide haunches over the rear wheels; mid-engine supercar proportions.
- BODY COLOUR: one single continuous high-gloss automotive clearcoat in vivid MAGMA ORANGE
  (molten-lava orange, approx #EE4B1E to #F4581F). NOT candy red, NOT amber yellow, NOT metallic
  copper, NOT matte. Deep wet reflections; one sharp specular thread along the fender crown.
- FRONT LIGHT SIGNATURE (the single most important brand cue): the GENESIS "TWO LINES" - exactly
  TWO ultra-thin horizontal LED light blades per side, stacked one above the other with a narrow
  dark gap between them, each only 8-10 mm tall, running almost the full width of the car and
  tapering to a needle point at the outer fender edge; cool white with a faint warm core.
  There are NO other light sources on the front: no round headlamps, no projector pods,
  no third strip, no fog lamps.
- FRONT FASCIA: below the light blades, one large blacked-out lower intake filled with dark
  diamond-lattice mesh; a gloss-black carbon-fibre front splitter skimming the tarmac;
  one small polished chrome GENESIS winged emblem centred just above the intake.
- GREENHOUSE: a single seamless wraparound canopy of very dark smoked glass; blacked-out floating
  roof; occupants never visible.
- SIDES: clean unbroken door surfaces, no door handles, no visible panel gaps; a deep air intake
  carved into the flank just behind the door; gloss-black carbon side skirts.
- WHEELS: satin BRONZE-GOLD forged multi-spoke wheels (many thin machined spokes), 22-inch,
  ultra-low-profile black performance tyres, gloss-black brake calipers, no wheel logos.
- SURFACE LANGUAGE: minimal and sculptural. No aggressive slashes, no fake vents, no rear wing,
  no roof scoop, no racing livery, no numbers, no decals, no text anywhere on the car.
```

### 블록 C — 촬영 · 색감 고정

```text
STYLE: photoreal high-end automotive commercial cinematography, shot on ARRI Alexa 35 with
Panavision anamorphic prime lenses, subtle horizontal lens flare, fine natural filmic grain,
Kodak 2383 print emulation, deep true blacks with clean shadow detail, warm orange highlights
against cool neutral shadows, physically accurate raytraced reflections and specular highlights.
16:9 aspect ratio, 1920x1080, ultra detailed, sharp focus on the vehicle.
```

### 블록 D — 변형 차단 (네거티브)

```text
NEGATIVE: round headlights, quad projector headlamps, chrome grille, framed mesh grille,
any third light line, duplicated light bars, Ferrari or Lamborghini or McLaren or Porsche design
cues, any other brand badge, four doors, sedan or SUV body, tall ride height, large rear wing,
roof scoop, racing livery, race numbers, sponsor decals, text or lettering on the bodywork,
visible door handles, licence plate, red paint, yellow paint, matte paint, two-tone paint,
chrome wheels, black five-spoke wheels, people or a driver visible through the glass, film crew
reflections, fisheye distortion, lens dirt, watermark, logo overlay, oversaturated HDR,
plastic CGI look, extra wheels, deformed proportions, blurry, low resolution.
```

---

## 프롬프트 개선 로그 — S1

| 항목 | 내용 |
|---|---|
| **수정 전** | `genesis magma supercar in the dark with its headlights on, cinematic, 8k` |
| **발생한 문제** | ① **둥근 4등 헤드램프**가 생성되어 제네시스 '두 줄' 시그니처 소실 ② 없어야 할 **크롬 그릴 프레임** 추가 ③ 차체 전체에 조명이 균등하게 깔려 "어둠 속" 콘셉트 붕괴 ④ 페라리 · 맥라렌 계열 조형으로 회귀 |
| **수정 내용** | **1) 광원 규정을 절대 조건으로 격상** — `The ONLY illumination in the entire frame comes from the car's own two-line LED blades`. *모델이 '시네마틱'을 조명 추가로 해석했기 때문에, 광원 개수 자체를 못 박아야 암전이 유지된다.*<br>**2) 램프를 수치로 기술** — `exactly TWO ... each only 8-10 mm tall, tapering to a needle point`. *'두 줄 헤드라이트' 같은 상대적 표현은 모델이 학습한 일반 슈퍼카 사전값에 밀린다. 절대값으로 지정해야 우선순위가 뒤집힌다.*<br>**3) 금지 조항 명시** — 네거티브에 `round headlights / chrome grille / Ferrari or McLaren design cues` 추가<br>**4) 노출 지시 정량화** — `About 80% of the bodywork dissolves into pure black`<br>**5) 참조 이미지 3장 고정 입력** — 텍스트 단독 기술을 포기하고 다중 참조로 전환 |
| **결과 변화** | 두 줄 램프 시그니처가 안정적으로 재현되고 크롬 그릴 · 둥근 램프 오생성이 사라졌다. **이 구조가 그대로 블록 A · D의 원형이 되어 나머지 4개 씬에 재사용됐다.** |

---

## 최종 영상 파일 정보

| 항목 | 값 |
|---|---|
| 파일명 | `GM_AwakenTheSilence_16x9_1080p30_v01.mp4` |
| **길이** | **9.8초** — 과제 요건 «10초 이내» 충족 |
| 해상도 | **1920 × 1080** (16:9) |
| 프레임레이트 | 약 60fps |
| 비디오 · 오디오 코덱 | **H.264** (약 15,400 kbps) · **AAC** (128 kbps) |
| 파일 크기 | 18.4 MB |
| 세로 비율 버전 | `03_추가_버전/GM_AwakenTheSilence_9x16_720x1280_v01.mp4`<br>720 × 1280 / 24fps / H.264 · AAC / 2.6 MB / 동일 9.8초 |

**구성 소스** — 이미지 5장(Gemini) → Veo 3.1 영상 변환 / 내레이션 2컷(ElevenLabs) / 배경음악(Flow Music)

**적용한 제약** — 직접 촬영 영상과 유료 스톡을 일절 사용하지 않았고 **모든 시각 · 청각 소스가 생성형 AI 결과물**이다. 인물은 전 씬 프롬프트에서 명시 배제했다. CapCut은 컷 편집 · 자막 · 오디오 레벨 · 인코딩에만 사용했다. 영상 변환은 크레딧 소모가 크므로 **이미지 5장을 모두 확정한 뒤** 진입했고, 통상 6~8컷으로 구성할 10초 광고를 **5컷으로 압축**했다.

---

## 부록 — 씬별 이미지 프롬프트 원문

각 프롬프트 뒤에 **블록 A · C · D를 원문 그대로 이어 붙여** 사용했다. 영상(I2V) 프롬프트는 [스토리보드 PDF](GM_Storyboard_GenesisMagma.pdf) 참조.

<details>
<summary><b>S1 — 잠식 SLEEP</b></summary>

```text
[SCENE] A pitch-black featureless studio void. The GENESIS MAGMA GT sits perfectly still,
dead centre, photographed head-on from an extremely low camera position 40 cm above a wet,
polished black floor. The ONLY illumination in the entire frame comes from the car's own
two-line LED blades, which have just switched on: they throw a soft, low-intensity MAGMA ORANGE
bloom that licks upward across the carbon front splitter, the lower intake mesh, the crowns of
both front fenders and the leading edge of the hood dome. About 80% of the bodywork dissolves
into pure black - only that orange rim-light and one faint specular thread along the top of each
fender describe the silhouette. A long mirrored orange reflection of the two light blades
stretches toward the camera across the wet floor. Very faint heat shimmer rises from the lower
intake. Volumetric haze. Deep empty negative space above and around the car. Absolutely no
background elements, no set, no horizon, no text, no logo graphics.
[CAMERA] 50 mm anamorphic, head-on, perfectly symmetrical composition, the car occupying the
lower-centre third of the frame with generous black headroom, T2.8, deep focus on the front end.
```
</details>

<details>
<summary><b>S2 — 각성 PULSE</b></summary>

```text
[SCENE] Still inside the same pitch-black studio void as the previous shot, on the same wet
polished black floor. The camera has moved to a low front three-quarter angle from the driver's
side, 50 cm off the ground. One single hard, narrow raking key light travels across the car from
the far side, moving from the nose toward the tail - it peels the MAGMA ORANGE bodywork out of
the darkness in one continuous sweep, igniting a long liquid specular highlight that runs along
the front fender crown, over the hood dome, along the clean door shoulder and down into the rear
haunch. The two front light blades stay lit and flare slightly. The near front wheel - satin
bronze-gold forged multi-spoke - is caught mid-rotation, the gloss-black brake caliper glinting
between the spokes. Heat shimmer pours from the lower intake and from the deep flank intake
behind the door. A thin orange reflection smears along the wet floor. Volumetric haze, hard
negative space, no background whatsoever, no text, no logo graphics.
[CAMERA] 40 mm anamorphic, low front three-quarter, T2.0, the nose razor sharp and the rear
falling into soft focus, strong contrast, deep true blacks.
```
</details>

<details>
<summary><b>S3 — 점화 IGNITION</b></summary>

```text
[SCENE] HARD CUT to blazing late-afternoon daylight. The GENESIS MAGMA GT is exploding out of a
corner directly toward the camera on a wide, sun-bleached mountain race circuit - exactly the
environment of the reference photograph: broad grey asphalt with a white outer line and a faint
red-and-white kerb, dry pale-gold grass on the verge, and a huge dark-green forested mountain
ridge rising behind, atmospherically compressed and thrown out of focus. A low golden sun rakes
in from camera-right, setting the MAGMA ORANGE paint on fire and throwing one hard, long shadow
to the left across the tarmac. The two front light blades burn bright even in daylight. The
carbon front splitter is millimetres from the asphalt; the bronze forged wheels are motion-blurred
into discs; a faint wisp of tyre smoke and a rippling heat-haze wake trail behind the rear
haunches. The road surface streaks with speed blur while the car itself stays razor sharp.
No text, no signage, no advertising boards, no spectators, no other vehicles, no logo graphics.
[CAMERA] ground-level 35 mm anamorphic tracking shot, lens only 25 cm above the asphalt, the car
filling the centre of the frame and rushing toward the lens, one horizontal lens flare across the
top of the frame, 1/60 shutter motion blur, T4.
```
</details>

<details>
<summary><b>S4 — 지배 MASTERY</b></summary>

```text
[SCENE] The same mountain circuit seconds later, in the same golden late-afternoon light, seen
from a low aerial position about 4 metres above and slightly behind the car. The GENESIS MAGMA GT
sweeps through a long left-hand curve, its body completely flat with no roll, the outside bronze
wheels visibly loaded, the whole orange form reading as one unbroken sculpture against the grey
asphalt. The low sun comes from behind camera-left, throwing a long stretched shadow across the
track and setting a burning highlight along the entire top surface of the car. Heat shimmer boils
off the rear deck. Ahead, at the end of the straight on the right-hand side of the frame, the
black mouth of a plain concrete tunnel waits, and the car is already diving into it - the darkness
has swallowed the front half of the body and only the two front light blades and the orange glow
of the rear bodywork still burn inside that shadow. The right-hand third of the frame is already
pure black. No text, no signage, no advertising boards, no spectators.
[CAMERA] low aerial crane tracking shot descending and pushing forward with the car, 50 mm
anamorphic, subtle roll, deep focus, 1/60 shutter motion blur on the road surface.
```
</details>

<details>
<summary><b>S5 — 각인 AWAKEN</b></summary>

```text
[SCENE] Absolute blackness again - the mirror image of the opening shot. The GENESIS MAGMA GT
sits motionless, dead centre, head-on, in the same featureless void on the same wet polished
black floor, photographed from the same extremely low camera height of 40 cm. The two-line LED
blades burn steady and slightly brighter than in the opening frame. The MAGMA ORANGE bloom across
the carbon front splitter, the lower intake, the fender crowns and the hood dome is warmer and
fuller than before, as if the bodywork is still radiating heat from the run. The small polished
chrome GENESIS winged emblem catches one clean specular glint. A long mirrored orange reflection
reaches toward the camera across the wet floor.
IMPORTANT: leave a large, completely empty, pure black area BELOW the car - deliberate negative
space reserved for a wordmark to be composited later. Generate absolutely no text, no lettering,
no typography, no logo graphics in the image itself.
[CAMERA] 50 mm anamorphic, head-on, perfectly symmetrical, framed slightly wider than the opening
shot so the car sits smaller in frame with more surrounding darkness, T2.8.
```
</details>

---

*본 문서는 교육 과정(B1-2 GenAI 기초 2) 학습 목적의 기획 산출물이다. 제네시스 및 Magma는 현대자동차그룹의 상표이며, 본 기획은 브랜드와의 공식 관계나 승인을 나타내지 않는다.*
