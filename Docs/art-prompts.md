# DEV : SURVIVE — 픽셀아트 AI 생성 프롬프트

## 툴 & 스펙

- **AI 툴**: Midjourney v6
- **캐릭터/몬스터**: 48×48px (모바일 2x 스케일 → 화면상 96px)
- **보스**: 96×96px
- **UI 아이콘**: 24×24px
- **배경**: 480×270px (16:9)

---

## 공통 베이스 토큰

모든 프롬프트 뒤에 고정으로 붙이기:

```
pixel art, 48x48 game sprite, retro 16-bit style, clean crisp pixels,
no anti-aliasing, no blur, transparent background, limited color palette,
2D side-scrolling mobile game asset --v 6 --style raw --ar 1:1
```

> 같은 캐릭터 변형 시: `--seed [첫 생성 seed값]` 고정
> 스타일 통일 시: `--sref [첫 결과 이미지 URL]`

---

## 플레이어 캐릭터

### 주니어 🟢

```
pixel art 48x48 game sprite, young Korean male office worker,
wearing green hoodie and jeans, carrying a worn laptop bag,
tired sleepy expression, chibi proportions, side view, idle pose,
retro 16-bit style, clean pixels, transparent background,
green color accent, limited 16-color palette --v 6 --style raw --ar 1:1
```

**Run (4프레임 스프라이트 시트)**
```
[위 프롬프트에서 idle pose 대신]
running pose, legs mid-stride, determined face, hoodie flapping,
pixel art sprite sheet 4 frames horizontal --ar 4:1
```

---

### 미들 🔵

```
pixel art 48x48 game sprite, Korean male office worker mid-career,
wearing business casual blue shirt and slacks, confident posture,
holding coffee cup, chibi proportions, side view, idle pose,
blue color accent, clean 16-bit pixel art, transparent background --v 6 --style raw --ar 1:1
```

---

### 시니어 🟡

```
pixel art 48x48 game sprite, experienced Korean male developer,
wearing yellow dress shirt rolled up sleeves, reading glasses,
calm stoic expression, chibi proportions, side view, idle pose,
gold yellow color accent, clean pixel art, transparent background --v 6 --style raw --ar 1:1
```

---

### 디렉터 🔴

```
pixel art 48x48 game sprite, Korean male tech director,
wearing sharp red-accent black suit, slicked hair, commanding aura,
holding a smartphone, chibi proportions, side view, idle pose,
red and black color accent, clean 16-bit pixel art, transparent background --v 6 --style raw --ar 1:1
```

---

## 몬스터

### 버그 — 일반 근접

```
pixel art 48x48 game sprite, cute evil computer bug monster,
small beetle with circuit board shell pattern, glowing red eyes,
menacing smile, side view, idle pose, dark purple and red palette,
retro 16-bit game enemy sprite, transparent background --v 6 --style raw --ar 1:1
```

---

### 마감데드라인 — 원거리

```
pixel art 48x48 game sprite, evil floating calendar monster,
angry red calendar with arms and legs, deadline date written on it,
throwing paper projectiles, side view, orange and red color scheme,
retro 16-bit game enemy, transparent background --v 6 --style raw --ar 1:1
```

---

### 야근 요정 — 돌격형

```
pixel art 48x48 game sprite, creepy overwork fairy monster,
small zombie office worker floating with dark aura,
hollow eyes with bags, loose tie, coffee cup weapon,
dark green and gray palette, fast movement pose,
retro 16-bit game enemy, transparent background --v 6 --style raw --ar 1:1
```

---

### 레거시 코드 — 탱커

```
pixel art 64x64 game sprite, massive ancient code golem monster,
body made of stacked floppy disks and punch cards,
slow lumbering pose, mossy old hardware texture,
brown and gray palette, retro 16-bit game tank enemy, transparent background --v 6 --style raw --ar 1:1
```

---

### QA팀장 — 미니보스

```
pixel art 64x64 game sprite, menacing QA team leader boss,
Korean female in strict formal suit, holding clipboard and red pen,
intense critical gaze, semi-transparent bug magnifier aura,
purple and red accent, 16-bit retro boss sprite, transparent background --v 6 --style raw --ar 1:1
```

---

### CTO — 최종 보스

```
pixel art 96x96 game sprite, imposing CTO final boss character,
tall Korean male in black executive suit, glowing eyes,
surrounded by floating screens and graphs, dramatic pose,
dark red and gold accent, 16-bit retro JRPG boss sprite style,
transparent background --v 6 --style raw --ar 1:1
```

---

## 배경

### 게임플레이 오피스 복도 (패럴랙스 3레이어)

**레이어 1 — 원경**
```
pixel art wide background, 480x270, modern Korean office building interior,
far background layer, dark hallway with glowing monitor lights,
deep blue and gray tones, minimal detail, parallax background layer 1,
retro 16-bit style, no characters --v 6 --style raw --ar 16:9
```

**레이어 2 — 중경**
```
pixel art 480x270, office corridor mid-layer, cubicle walls and partitions,
scattered monitors with code on screens, warm yellow ceiling lights,
parallax background layer 2, retro 16-bit style --v 6 --style raw --ar 16:9
```

**레이어 3 — 근경 플랫폼**
```
pixel art 480x270, office floor platform layer, desk platforms and server rack platforms,
foreground tileset, keyboard and mouse props, retro 16-bit game platform,
clean pixel art, muted color --v 6 --style raw --ar 16:9
```

---

### 타이틀 — 야경 오피스

```
pixel art 480x270, cinematic Korean city office building at night,
glowing windows forming code patterns, dramatic sky,
title screen background, blue and gold palette,
retro 16-bit pixel art, detailed cityscape --v 6 --style raw --ar 16:9
```

---

### 로비 — 사무실 내부

```
pixel art 480x270, cozy Korean office interior, lobby hub scene,
desks with computers, whiteboard with stats, trophy shelf,
warm lighting, static background, retro 16-bit RPG style --v 6 --style raw --ar 16:9
```

---

## UI

### HUD 요소

**HP/MP 바**
```
pixel art game UI set, HP bar and MP bar with decorative frame,
green HP fill, blue MP fill, pixelated font labels,
retro 16-bit RPG HUD style, dark border, transparent background,
game interface asset --v 6 --style raw --ar 3:1
```

**스탯 아이콘 5종**
```
pixel art icon set 24x24 each, 5 stat icons in a row:
heart (Lives), red heart (HP), lightning bolt (CodingPower),
blue orb (MP), cross/star (Faith),
retro 16-bit RPG style, clean pixel icons, transparent background --v 6 --style raw --ar 5:1
```

**직급 뱃지 4종**
```
pixel art badge icon set 24x24, 4 rank badges:
green circle badge "Jr", blue circle badge "Mid",
yellow diamond badge "Sr", red crown badge "Dir",
retro pixel game UI icons, transparent background --v 6 --style raw --ar 4:1
```

---

## 이펙트

**기본 공격 타격**
```
pixel art hit effect sprite sheet, 4 frames, impact slash with sparks,
bright yellow and white, transparent background, 48x48 each frame --v 6 --style raw --ar 4:1
```

**스킬 (직급별 공통 베이스)**
```
pixel art skill effect sprite sheet, 6 frames, magical energy burst,
[색상 지정: 주니어=green / 미들=blue / 시니어=yellow / 디렉터=red],
transparent background, 64x64 each frame --v 6 --style raw --ar 6:1
```

**레벨업 / 전직**
```
pixel art level up effect, golden sparkle burst, upward light beam,
celebratory stars, 6 frames sprite sheet, transparent background --v 6 --style raw --ar 6:1
```

**과로사 게임오버**
```
pixel art death effect, spiral of ZZZ and coffee cups, gray smoke,
dark overlay vignette, moody dark tones, 4 frames --v 6 --style raw --ar 4:1
```

---

## 일관성 유지 체크리스트

- [ ] 첫 캐릭터 생성 후 **seed 값 기록** (Job ID에서 확인)
- [ ] 같은 캐릭터 변형 시 `--seed [값]` 고정
- [ ] 마음에 드는 결과물을 `--sref [URL]`로 스타일 레퍼런스 지정
- [ ] 캐릭터 일관성은 `--cref [URL]` 사용
- [ ] 후처리: **Aseprite**로 팔레트 정리 및 애니메이션 조정
