# 🎨 Design Inspiration & Favorites (Love.md)

내가 좋아하는 디자인 레퍼런스, 색상, 질감 및 컴포넌트 모음입니다.

---

## 1. mira (https://mira-inc.jp/)

- **URL**: [https://mira-inc.jp/](https://mira-inc.jp/)
- **특징 및 선호 포인트**:
  - 몽환적이고 부드러운 오라(Aura)/메시 그라디언트 배경 효과
  - 은은하게 번지는 파스텔톤 컬러감과 유리알/오로라 같은 부드러운 질감

### 🎨 핵심 컬러 팔레트 (Color Palette)

| 구분 | 색상 코드 (HEX) | 프리뷰 / 설명 |
| :--- | :--- | :--- |
| **Pastel Lilac** | `#E9E0F3` | 부드럽고 차분한 라벤더/연보라색 |
| **Pastel Mint Ice** | `#E4F9F8` | 맑고 산뜻한 연민트/아이스 시안 |
| **Highlight White** | `#FFFFFF` | 중앙과 하이라이트 부분의 빛나는 화이트 |
| **Body Text Gray** | `#6E6E6E` | 텍스트 가독성을 위한 소프트 차콜 그레이 |

### 💡 구현 원리 & 레퍼런스 코드 (Implementation Details)

mira 사이트는 캔버스(Canvas) 위에 연보라, 연민트, 화이트 원형 파티클을 궤도 운동시키고, CSS 필터로 강한 블러를 주어 부드러운 텍스처를 만듭니다.

#### 1) CSS 블러 & 캔버스 컨테이너
```css
.bg_gradient {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: #ffffff;
  filter: blur(60px); /* 몽환적인 질감의 핵심 */
  z-index: -1;
}

@media (orientation: portrait) {
  .bg_gradient {
    filter: blur(20px);
  }
}
```

#### 2) 순수 CSS로 유사한 오라/질감 그라디언트 구현 (CSS Mesh Gradient 대체안)
```css
.aura-background {
  width: 100%;
  height: 100vh;
  background-color: #ffffff;
  background-image: 
    radial-gradient(at 20% 30%, #e9e0f3 0px, transparent 50%),
    radial-gradient(at 80% 20%, #e4f9f8 0px, transparent 50%),
    radial-gradient(at 40% 80%, #e9e0f3 0px, transparent 50%),
    radial-gradient(at 80% 80%, #e4f9f8 0px, transparent 50%);
  filter: blur(40px);
}
```

---

## 2. Here & Away - Web Design (Behance)

- **URL**: [https://www.behance.net/gallery/248423965/Here-Away-Web-Design](https://www.behance.net/gallery/248423965/Here-Away-Web-Design?tracking_source=curated_galleries_ui-ux)
- **디자이너/스튜디오**: Andrea Jelić, Duo Studio
- **선호 포인트**: **미니멀리즘한 구조 & 레이아웃**
- **특징 및 디자인 분석**:
  - **에디토리얼 미니멀리즘(Editorial Minimalism)**: 불필요한 장식 요소를 배제하고 충분한 여백(Whitespace)과 정갈한 그리드를 활용해 콘텐츠에 집중
  - **타이포그래피 위계(Hierarchy)**: 클래식하고 우아한 세리프(Serif) 타이틀과 절제된 산세리프(Sans-serif) 메타/라벨 조합
  - **이미지 중심의 카드 구성**: 건축과 공간 사진을 깔끔한 프레임 안에 배치하여 세련된 분위기 연출
  - **뉴트럴 톤 베이스**: 따뜻하고 차분한 오프화이트/모노톤 컬러로 콘텐츠(사진)를 돋보이게 하는 배경 구조

### 🎨 핵심 컬러 & 무드 (Color Mood)

| 구분 | 색상 코드 (HEX) | 설명 |
| :--- | :--- | :--- |
| **Clean Background** | `#F9F9F8` / `#FFFFFF` | 정갈하고 여백이 돋보이는 웜 화이트 베이스 |
| **Deep Charcoal** | `#1A1A1A` | 높은 가독성과 미니멀한 느낌을 주는 메인 텍스트 |
| **Muted Gray** | `#757575` | 캡션, 서브 텍스트, 보더용 절제된 그레이 |

### 💡 미니멀리즘 구조 컴포넌트 예시 (Minimalist Card Component)

```html
<article class="minimal-card">
  <div class="image-wrapper">
    <img src="stay-image.jpg" alt="Destination" />
  </div>
  <div class="content">
    <span class="category">Curated Stay — Kyoto</span>
    <h3 class="title">Quiet Architecture in the Hills</h3>
    <p class="description">A slow-living sanctuary designed around light and stone.</p>
  </div>
</article>

<style>
.minimal-card {
  max-width: 480px;
  background: transparent;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.image-wrapper {
  position: relative;
  overflow: hidden;
  border-radius: 4px;
  aspect-ratio: 4 / 3;
}

.image-wrapper img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
}

.minimal-card:hover .image-wrapper img {
  transform: scale(1.03);
}

.category {
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: #757575;
}

.title {
  font-family: 'Playfair Display', serif; /* 세리프 폰트 */
  font-size: 1.5rem;
  font-weight: 400;
  color: #1a1a1a;
  margin: 4px 0 8px 0;
  line-height: 1.3;
}

.description {
  font-size: 0.9rem;
  color: #555555;
  line-height: 1.6;
}
</style>
```

---

## 3. Permanent Collection (Behance)

- **URL**: [https://www.behance.net/gallery/250719359/Permanent-Collection](https://www.behance.net/gallery/250719359/Permanent-Collection?tracking_source=curated_galleries_ui-ux)
- **디자이너**: Ye Eun Han
- **선호 포인트**: **에디토리얼 커머스 & 감성적인 슬로우 브라우징 구조**
- **특징 및 디자인 분석**:
  - **스토리텔링형 이커머스(Editorial Shopping Experience)**: 단순 상품 판매 목적을 넘어 장인의 이야기(Maker Stories)와 큐레이션된 오브제를 도록처럼 소개하는 인터페이스
  - **절제된 타이포그래피 & 얇은 라인 디테일**: 과도한 박스/그림자를 지양하고 1px의 미세한 보더와 여백으로 섹션을 분리
  - **오브제 중심의 비대칭 그리드**: 규격화된 상품 목록에서 벗어나 여유롭고 리듬감 있는 배치를 통해 감도 높은 무드 연출
  - **따뜻한 어스톤(Earth-tone) 뉴트럴 컬러**: 자연스러운 샌드/아이보리/린넨 톤으로 차분하고 고급스러운 질감 형성

### 🎨 핵심 컬러 & 무드 (Color Palette)

| 구분 | 색상 코드 (HEX) | 설명 |
| :--- | :--- | :--- |
| **Warm Sand / Linen** | `#F5F2EB` | 편안하고 따뜻한 질감의 베이지/린넨 배경 |
| **Soft Cream** | `#FAF8F5` | 서브 섹션 및 카드 배경용 부드러운 크림톤 |
| **Dark Espresso Charcoal**| `#23211F` | 따뜻한 톤과 어우러지는 다크 에스프레소/차콜 텍스트 |
| **Subtle Line Gray** | `#E5E0D8` | 1px 미세 구분선(Border)용 소프트 뉴트럴 |

### 💡 에디토리얼 스토리텔링 아이템 컴포넌트 예시 (Editorial Story Item Component)

```html
<section class="story-product-item">
  <div class="story-content">
    <span class="maker-tag">Maker Story No. 04</span>
    <h2 class="item-title">Hand-Thrown Ceramic Vessel</h2>
    <p class="story-desc">
      Crafted by local artisans using volcanic clay. Designed to elevate everyday rituals with timeless form and imperfect texture.
    </p>
    <div class="item-meta">
      <span class="price">$140</span>
      <a href="#" class="view-link">Explore Object →</a>
    </div>
  </div>
  <div class="story-media">
    <img src="ceramic-vessel.jpg" alt="Hand-Thrown Ceramic Vessel" />
  </div>
</section>

<style>
.story-product-item {
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  gap: 48px;
  padding: 64px 0;
  border-bottom: 1px solid #e5e0d8;
  background-color: #f5f2eb;
}

.story-content {
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding-left: 24px;
}

.maker-tag {
  font-size: 0.75rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: #7d776f;
}

.item-title {
  font-family: 'Cormorant Garamond', 'Playfair Display', serif;
  font-size: 2.25rem;
  font-weight: 300;
  color: #23211f;
  line-height: 1.2;
}

.story-desc {
  font-size: 0.95rem;
  color: #5a554e;
  line-height: 1.7;
  max-width: 420px;
}

.item-meta {
  display: flex;
  align-items: center;
  gap: 24px;
  margin-top: 12px;
}

.price {
  font-size: 1rem;
  font-weight: 500;
  color: #23211f;
}

.view-link {
  font-size: 0.85rem;
  color: #23211f;
  text-decoration: none;
  border-bottom: 1px solid #23211f;
  padding-bottom: 2px;
  transition: opacity 0.3s;
}

.view-link:hover {
  opacity: 0.6;
}

.story-media {
  width: 100%;
  aspect-ratio: 4 / 5;
  overflow: hidden;
}

.story-media img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

@media (max-width: 768px) {
  .story-product-item {
    grid-template-columns: 1fr;
    gap: 32px;
  }
  .story-content {
    padding-left: 0;
  }
}
</style>
```

---

## 4. M6 - UX/UI & Exhibition (Behance)

- **URL**: [https://www.behance.net/gallery/228756959/M6-UXUI-Exhibition](https://www.behance.net/gallery/228756959/M6-UXUI-Exhibition?tracking_source=curated_galleries_ui-ux)
- **디자이너**: Luca Chiavaroli
- **선호 포인트**: **다크 아카이브 & 데이터 기반 테크니컬 인터랙션 구조**
- **특징 및 디자인 분석**:
  - **다크 모드 & 고대비 아카이브(Dark Immersive Archive)**: 지진 기록 및 인터뷰를 담아내는 묵직한 다크 배경과 선명한 화이트 타이포그래피의 강렬한 대비
  - **테크니컬 그리드 & 인덱스 넘버링**: 데이터, 타임스탬프, 좌표, 진도(Magnitude)를 정밀하게 정리한 모노스페이스(Monospace) 폰트와 얇은 프레임 라인
  - **파형(Waveform) & 타임라인 시각화**: 지진파 및 시간축 인터랙션을 UI 요소에 결합하여 직관적이면서도 미학적인 데이터 경험 제공
  - **테크니컬 미니멀리즘(Technical Minimalism)**: 절제된 구조와 날카로운 보더 선, 마이크로 인터랙션으로 프로페셔널한 아카이브 무드 연출

### 🎨 핵심 컬러 팔레트 (Color Palette)

| 구분 | 색상 코드 (HEX) | 설명 |
| :--- | :--- | :--- |
| **Obsidian Deep Black** | `#0D0E11` | 깊이감 있고 차분한 메인 다크 배경 |
| **Elevated Dark Slate** | `#16181D` | 카드, 모달, 패널용 다크 서브 배경 |
| **Seismic Accent Red** | `#FF3B30` | 알림, 강조 지표, 지진파용 포인트 레드 |
| **High-Contrast White** | `#FFFFFF` / `#ECEEF2` | 선명한 가독성의 메인 텍스트 |
| **Technical Grid Line** | `#262933` | 정밀한 그리드와 분할을 위한 1px 보더 라인 |

### 💡 다크 아카이브 데이터 카드 컴포넌트 예시 (Dark Technical Archive Card)

```html
<article class="archive-card">
  <div class="card-header">
    <span class="record-id">REC_2016.08.24 // 03:36:32</span>
    <span class="magnitude-tag">M 6.0</span>
  </div>
  <div class="waveform-indicator">
    <div class="wave-line"></div>
  </div>
  <h3 class="archive-title">Accumoli Seismic Memory</h3>
  <p class="archive-summary">
    A digital testimony of spatial transformation and collective remembrance recorded across central Italy.
  </p>
  <div class="card-footer">
    <span class="meta-label">STATUS: ARCHIVED</span>
    <a href="#" class="read-action">ACCESS TESTIMONY →</a>
  </div>
</article>

<style>
.archive-card {
  max-width: 440px;
  background-color: #16181d;
  border: 1px solid #262933;
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 16px;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  transition: border-color 0.3s, transform 0.3s;
}

.archive-card:hover {
  border-color: #ff3b30;
  transform: translateY(-2px);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-family: ui-monospace, "SF Mono", monospace;
  font-size: 0.75rem;
}

.record-id {
  color: #8c909e;
  letter-spacing: 0.05em;
}

.magnitude-tag {
  background: rgba(255, 59, 48, 0.15);
  color: #ff3b30;
  padding: 2px 8px;
  border-radius: 2px;
  font-weight: 700;
}

.waveform-indicator {
  width: 100%;
  height: 2px;
  background: #262933;
  position: relative;
  overflow: hidden;
}

.wave-line {
  position: absolute;
  top: 0;
  left: 0;
  width: 30%;
  height: 100%;
  background: #ff3b30;
}

.archive-title {
  font-size: 1.35rem;
  font-weight: 600;
  color: #eceef2;
  margin: 0;
  line-height: 1.3;
}

.archive-summary {
  font-size: 0.88rem;
  color: #9da2b0;
  line-height: 1.6;
  margin: 0;
}

.card-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 16px;
  border-top: 1px solid #262933;
  font-family: ui-monospace, "SF Mono", monospace;
  font-size: 0.75rem;
}

.meta-label {
  color: #636875;
}

.read-action {
  color: #eceef2;
  text-decoration: none;
  font-weight: 500;
  transition: color 0.2s;
}

.read-action:hover {
  color: #ff3b30;
}
</style>
```

---

## 5. UNLABELED (Behance)

- **URL**: [https://www.behance.net/gallery/241465913/UNLABELED](https://www.behance.net/gallery/241465913/UNLABELED?tracking_source=curated_galleries_ui-ux)
- **디자이너**: KyungHoon Choi, Seongmin LEE
- **선호 포인트**: **트렌디한 패션/컬처 플랫폼 & 다이내믹 인터랙션 레이아웃**
- **특징 및 디자인 분석**:
  - **컨템포러리 스트리트 & 하이엔드 패션 감성**: 기존의 정형화된 라벨을 탈피하고 유저의 개성과 룩북을 강조하는 감각적인 인터페이스
  - **볼드 타이포그래피 & 오버랩 레이아웃**: 시선을 사로잡는 대담한 스케일의 영문 산세리프와 이미지 위 텍스트 오버레이 구조
  - **모바일 퍼스트 인터랙티브 칩 & 피드**: 직관적인 태그 시스템, 스와이프 기반 룩북 갤러리 및 모던한 필터링 인터페이스
  - **모노크롬 베이스 + 일렉트릭 네온 포인트**: 블랙 & 화이트의 미니멀한 베이스에 트렌디한 네온 라임/그린 포인트로 강렬한 에너지 부여

### 🎨 핵심 컬러 팔레트 (Color Palette)

| 구분 | 색상 코드 (HEX) | 설명 |
| :--- | :--- | :--- |
| **Pure Street Black** | `#0A0A0A` | 모던하고 볼드한 메인 다크/텍스트 컬러 |
| **Electric Neon Lime** | `#CCFF00` | 개성과 액센트를 극대화하는 트렌디 네온 라임 |
| **Clean Background** | `#FFFFFF` | 룩북과 아이템을 살려주는 클린 화이트 |
| **Off-White Surface** | `#F5F5F7` | 서브 카드, 태그 칩, 입력창용 라이트 그레이 |
| **Muted Dark Gray** | `#666666` | 메타 정보 및 보조 텍스트용 그레이 |

### 💡 트렌디 패션 룩북 & 태그 카드 컴포넌트 예시 (Fashion Lookbook & Tag Card)

```html
<article class="lookbook-card">
  <div class="media-container">
    <img src="lookbook-sample.jpg" alt="UNLABELED Lookbook" />
    <span class="neon-badge">NEW DROP</span>
    <div class="tag-chips">
      <span class="chip">#Oversized</span>
      <span class="chip">#CyberStreet</span>
    </div>
  </div>
  <div class="card-info">
    <div class="brand-row">
      <span class="brand-name">UNLABELED VOL.03</span>
      <span class="item-season">FW26</span>
    </div>
    <h3 class="look-title">Deconstructed Modular Jacket</h3>
    <div class="action-row">
      <span class="price">₩248,000</span>
      <button class="add-btn">QUICK ADD +</button>
    </div>
  </div>
</article>

<style>
.lookbook-card {
  max-width: 400px;
  background: #ffffff;
  border-radius: 12px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.04);
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.lookbook-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.08);
}

.media-container {
  position: relative;
  width: 100%;
  aspect-ratio: 3 / 4;
  overflow: hidden;
  background: #f5f5f7;
}

.media-container img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.lookbook-card:hover .media-container img {
  transform: scale(1.04);
}

.neon-badge {
  position: absolute;
  top: 14px;
  left: 14px;
  background-color: #ccff00;
  color: #0a0a0a;
  font-size: 0.7rem;
  font-weight: 800;
  letter-spacing: 0.05em;
  padding: 4px 10px;
  border-radius: 999px;
}

.tag-chips {
  position: absolute;
  bottom: 14px;
  left: 14px;
  display: flex;
  gap: 6px;
}

.chip {
  background: rgba(10, 10, 10, 0.65);
  backdrop-filter: blur(8px);
  color: #ffffff;
  font-size: 0.72rem;
  font-weight: 500;
  padding: 4px 8px;
  border-radius: 6px;
}

.card-info {
  padding: 20px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.brand-row {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.06em;
  color: #888888;
}

.look-title {
  font-size: 1.15rem;
  font-weight: 700;
  color: #0a0a0a;
  margin: 0;
  line-height: 1.3;
}

.action-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 8px;
  padding-top: 12px;
  border-top: 1px solid #f0f0f0;
}

.price {
  font-size: 1.1rem;
  font-weight: 800;
  color: #0a0a0a;
}

.add-btn {
  background-color: #0a0a0a;
  color: #ffffff;
  border: none;
  font-size: 0.75rem;
  font-weight: 700;
  padding: 8px 14px;
  border-radius: 6px;
  cursor: pointer;
  transition: background-color 0.2s, color 0.2s;
}

.add-btn:hover {
  background-color: #ccff00;
  color: #0a0a0a;
}
</style>
```

---

## 6. Amigo. Amplifying Human Expertise with AI (Behance)

- **URL**: [https://www.behance.net/gallery/236440035/Amigo-Amplifying-Human-Expertise-with-AI](https://www.behance.net/gallery/236440035/Amigo-Amplifying-Human-Expertise-with-AI?tracking_source=curated_galleries_ui-ux)
- **디자이너/스튜디오**: S25 Studio, Lorenzo Bocchi, Andrea Bianchi
- **선호 포인트**: **차세대 AI SaaS UI/UX & 글래스모피즘 보이스 인터랙션**
- **특징 및 디자인 분석**:
  - **AI 대화형 & 멀티모달 경험(Conversational & Voice UI)**: 음성 인터랙션, AI 클론(Digital Twin), 실시간 코칭 기능을 품은 차세대 지능형 플랫폼 인터페이스
  - **글래스모피즘 & 오라 글로우(Frosted Glass & Aura Glow)**: 반투명 유리 질감의 패널(`backdrop-filter: blur()`) 뒤로 은은하게 번지는 바이올렛/시안 오라 광원 효과
  - **보이스 비주얼라이저(Voice Waveform Indicator)**: 실시간 오디오 및 AI 처리 상태를 시각화하는 부드러운 파형 애니메이션
  - **프리미엄 다크 SaaS 룩앤필**: 미려한 네온 그라디언트와 군더더기 없는 모던 산세리프 폰트 조합으로 고도의 기술력과 신뢰감 표현

### 🎨 핵심 컬러 팔레트 (Color Palette)

| 구분 | 색상 코드 (HEX/RGBA) | 설명 |
| :--- | :--- | :--- |
| **Deep Space Dark** | `#0B0D14` | 깊이감 있고 세련된 메인 다크 배경 |
| **Electric Violet** | `#8B5CF6` / `#7C3AED` | AI 핵심 브랜드 및 오라 글로우 컬러 |
| **Cyan Spark** | `#06B6D4` | 실시간 보이스 및 활성 상태 하이라이트 |
| **Frosted Glass Panel** | `rgba(255, 255, 255, 0.05)` | 반투명 글래스모피즘 카드 배경 |
| **Crisp Slate White** | `#F8FAFC` | 선명하고 읽기 편한 헤드라인 및 본문 |

### 💡 글래스모피즘 AI 보이스 인터랙션 카드 컴포넌트 예시 (AI Voice Interaction Glass Card)

```html
<div class="ai-assistant-card">
  <div class="card-ambient-glow"></div>
  
  <div class="card-inner">
    <div class="ai-status-bar">
      <div class="status-indicator">
        <span class="pulse-dot"></span>
        <span class="status-text">Amigo AI • Listening</span>
      </div>
      <span class="model-badge">v2.4 Neural</span>
    </div>

    <div class="voice-wave-container">
      <div class="wave-bar bar-1"></div>
      <div class="wave-bar bar-2"></div>
      <div class="wave-bar bar-3"></div>
      <div class="wave-bar bar-4"></div>
      <div class="wave-bar bar-5"></div>
      <div class="wave-bar bar-4"></div>
      <div class="wave-bar bar-2"></div>
    </div>

    <p class="ai-prompt-caption">
      "How would you like to refine the product positioning for the upcoming release?"
    </p>

    <div class="ai-controls">
      <button class="voice-btn active">
        <span class="mic-icon">🎙️</span> Speak
      </button>
      <button class="text-input-btn">Type Message...</button>
    </div>
  </div>
</div>

<style>
.ai-assistant-card {
  position: relative;
  max-width: 440px;
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.04);
  backdrop-filter: blur(24px);
  -webkit-backdrop-filter: blur(24px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.4);
  overflow: hidden;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}

.card-ambient-glow {
  position: absolute;
  top: -40px;
  left: 50%;
  transform: translateX(-50%);
  width: 220px;
  height: 120px;
  background: radial-gradient(circle, rgba(139, 92, 246, 0.4) 0%, rgba(6, 182, 212, 0.2) 60%, transparent 80%);
  filter: blur(30px);
  pointer-events: none;
}

.card-inner {
  position: relative;
  padding: 28px;
  display: flex;
  flex-direction: column;
  gap: 20px;
  z-index: 1;
}

.ai-status-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.status-indicator {
  display: flex;
  align-items: center;
  gap: 8px;
}

.pulse-dot {
  width: 8px;
  height: 8px;
  background-color: #06b6d4;
  border-radius: 50%;
  box-shadow: 0 0 10px #06b6d4;
  animation: pulse-glow 1.5s infinite;
}

@keyframes pulse-glow {
  0%, 100% { opacity: 1; transform: scale(1); }
  50% { opacity: 0.4; transform: scale(0.85); }
}

.status-text {
  font-size: 0.8rem;
  font-weight: 600;
  color: #e2e8f0;
  letter-spacing: 0.02em;
}

.model-badge {
  font-size: 0.7rem;
  color: #8b5cf6;
  background: rgba(139, 92, 246, 0.15);
  border: 1px solid rgba(139, 92, 246, 0.3);
  padding: 2px 8px;
  border-radius: 999px;
  font-weight: 600;
}

.voice-wave-container {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  height: 48px;
  background: rgba(0, 0, 0, 0.25);
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.05);
}

.wave-bar {
  width: 4px;
  border-radius: 999px;
  background: linear-gradient(180deg, #06b6d4 0%, #8b5cf6 100%);
  animation: wave-anim 1.2s ease-in-out infinite alternate;
}

.bar-1 { height: 16px; animation-delay: 0.1s; }
.bar-2 { height: 28px; animation-delay: 0.3s; }
.bar-3 { height: 40px; animation-delay: 0.5s; }
.bar-4 { height: 24px; animation-delay: 0.2s; }
.bar-5 { height: 34px; animation-delay: 0.4s; }

@keyframes wave-anim {
  0% { transform: scaleY(0.4); }
  100% { transform: scaleY(1); }
}

.ai-prompt-caption {
  font-size: 1.05rem;
  line-height: 1.5;
  color: #f8fafc;
  font-weight: 400;
  margin: 0;
}

.ai-controls {
  display: flex;
  gap: 10px;
}

.voice-btn {
  flex: 1;
  background: linear-gradient(135deg, #8b5cf6 0%, #6366f1 100%);
  color: #ffffff;
  border: none;
  padding: 12px 18px;
  border-radius: 10px;
  font-weight: 600;
  font-size: 0.9rem;
  cursor: pointer;
  box-shadow: 0 4px 15px rgba(139, 92, 246, 0.35);
  transition: transform 0.2s, box-shadow 0.2s;
}

.voice-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(139, 92, 246, 0.5);
}

.text-input-btn {
  flex: 1.2;
  background: rgba(255, 255, 255, 0.06);
  color: #94a3b8;
  border: 1px solid rgba(255, 255, 255, 0.1);
  padding: 12px 18px;
  border-radius: 10px;
  font-size: 0.9rem;
  cursor: pointer;
  transition: background 0.2s, color 0.2s;
}

.text-input-btn:hover {
  background: rgba(255, 255, 255, 0.1);
  color: #ffffff;
}
</style>
```

---

## 7. VidGen - AI Video Creation & UX UI Design Dashboard (Behance)

- **URL**: [https://www.behance.net/gallery/220383971/VidGen-AI-Video-Creation-UX-UI-Design-Dashboard](https://www.behance.net/gallery/220383971/VidGen-AI-Video-Creation-UX-UI-Design-Dashboard?tracking_source=curated_galleries_ui-ux)
- **디자이너/스튜디오**: Rondesignlab, Jack R. and team
- **선호 포인트**: **AI 비디오 생성 스튜디오 대시보드 & 모듈러 타임라인/프롬프트 에디터 UI**
- **특징 및 디자인 분석**:
  - **전문가용 AI 크리에이티브 대시보드(AI Video Studio UX)**: 정적 이미지를 다이내믹 AI 비디오로 변환하는 생성 제어창, 파라미터 튜닝, 실시간 렌더링 프리뷰가 통합된 프로페셔널 인터페이스
  - **모듈러 3열 패널 구조**: 좌측(프리셋 및 모션 스타일 라이브러리), 중앙(비디오 캔버스 뷰어 & 키프레임 타임라인 트랙), 우측(카메라 앵글 및 모션 강도 컨트롤러)
  - **다크 스튜디오 룩앤필**: 영상 및 비주얼 에셋의 색감이 왜곡 없이 돋보이도록 최적화된 딥 차콜/옵시디언 베이스에 바이올렛/인디고 네온 액센트
  - **정밀한 타임라인 트랙 & 슬라이더 컴포넌트**: 재생 헤드(Playhead), 프레임 단위 탐색, 줌/스크롤 인터랙션

### 🎨 핵심 컬러 팔레트 (Color Palette)

| 구분 | 색상 코드 (HEX) | 설명 |
| :--- | :--- | :--- |
| **Deep Studio Black** | `#0C0D12` | 몰입감 높은 메인 스튜디오 캔버스 배경 |
| **Panel Dark Slate** | `#1A1C26` | 툴바, 사이드바, 컨트롤 패널 서브 배경 |
| **Electric Purple Accent** | `#7C3AED` | AI 렌더링, 제너레이트 버튼, 주요 활성 상태 |
| **Playhead Cyan** | `#06B6D4` | 타임라인 재생 헤드 및 키프레임 인디케이터 |
| **Grid & Border Line** | `#272A3B` | 정밀한 모듈 구분을 위한 1px 슬레이트 보더 |

### 💡 AI 비디오 생성 프롬프트 & 타임라인 컴포넌트 예시 (AI Video Prompt & Timeline Studio Bar)

```html
<div class="video-studio-panel">
  <!-- 비디오 프리뷰어 -->
  <div class="video-preview-area">
    <div class="video-placeholder">
      <span class="preview-tag">4K • 60 FPS • AI Camera Zoom</span>
      <div class="center-play-btn">▶</div>
    </div>
  </div>

  <!-- 하단 AI 생성 제어 & 타임라인 툴바 -->
  <div class="studio-controls">
    <!-- 프롬프트 인풋 바 -->
    <div class="prompt-bar">
      <div class="prompt-input-wrap">
        <span class="magic-icon">✨</span>
        <input type="text" placeholder="Describe camera movement, lighting, or motion dynamics..." value="Cinematic drone shot flying over misty mountain peak at sunrise, 8k hyper-realistic" />
      </div>
      <button class="btn-generate">Generate Video (4s)</button>
    </div>

    <!-- 미니멀 타임라인 트랙 -->
    <div class="timeline-container">
      <div class="timeline-header">
        <div class="time-readout">00:02.40 / 00:04.00</div>
        <div class="timeline-tools">
          <span class="tool-btn">✂️ Split</span>
          <span class="tool-btn">🔄 Loop</span>
          <span class="tool-btn">⚙️ Motion: 75%</span>
        </div>
      </div>
      <div class="timeline-track">
        <div class="playhead" style="left: 60%;">
          <div class="playhead-handle"></div>
          <div class="playhead-line"></div>
        </div>
        <div class="track-frames">
          <div class="frame-thumb"></div>
          <div class="frame-thumb"></div>
          <div class="frame-thumb"></div>
          <div class="frame-thumb"></div>
        </div>
      </div>
    </div>
  </div>
</div>

<style>
.video-studio-panel {
  max-width: 680px;
  background-color: #0c0d12;
  border: 1px solid #272a3b;
  border-radius: 18px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  box-shadow: 0 25px 60px rgba(0, 0, 0, 0.6);
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}

.video-preview-area {
  position: relative;
  width: 100%;
  aspect-ratio: 16 / 9;
  background: #141620;
  display: flex;
  align-items: center;
  justify-content: center;
}

.preview-tag {
  position: absolute;
  top: 14px;
  left: 14px;
  font-size: 0.72rem;
  background: rgba(0, 0, 0, 0.65);
  backdrop-filter: blur(8px);
  color: #94a3b8;
  padding: 4px 10px;
  border-radius: 6px;
  border: 1px solid rgba(255, 255, 255, 0.08);
}

.center-play-btn {
  width: 56px;
  height: 56px;
  border-radius: 50%;
  background: rgba(124, 58, 237, 0.85);
  backdrop-filter: blur(10px);
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.2rem;
  cursor: pointer;
  box-shadow: 0 0 25px rgba(124, 58, 237, 0.6);
  transition: transform 0.2s, background 0.2s;
}

.center-play-btn:hover {
  transform: scale(1.08);
  background: #7c3aed;
}

.studio-controls {
  padding: 20px;
  display: flex;
  flex-direction: column;
  gap: 16px;
  background-color: #161822;
  border-top: 1px solid #272a3b;
}

.prompt-bar {
  display: flex;
  gap: 10px;
}

.prompt-input-wrap {
  flex: 1;
  display: flex;
  align-items: center;
  gap: 10px;
  background: #0c0d12;
  border: 1px solid #272a3b;
  border-radius: 10px;
  padding: 0 14px;
}

.prompt-input-wrap input {
  flex: 1;
  background: transparent;
  border: none;
  color: #f8fafc;
  font-size: 0.85rem;
  padding: 12px 0;
  outline: none;
}

.btn-generate {
  background: linear-gradient(135deg, #7c3aed 0%, #6366f1 100%);
  color: #fff;
  border: none;
  padding: 0 18px;
  border-radius: 10px;
  font-weight: 600;
  font-size: 0.82rem;
  cursor: pointer;
  white-space: nowrap;
  box-shadow: 0 4px 15px rgba(124, 58, 237, 0.4);
  transition: opacity 0.2s;
}

.btn-generate:hover {
  opacity: 0.9;
}

.timeline-container {
  display: flex;
  flex-direction: column;
  gap: 10px;
  background: #0f1118;
  padding: 12px 14px;
  border-radius: 10px;
  border: 1px solid #272a3b;
}

.timeline-header {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: #94a3b8;
  font-family: ui-monospace, "SF Mono", monospace;
}

.timeline-tools {
  display: flex;
  gap: 12px;
}

.tool-btn {
  cursor: pointer;
  color: #cbd5e1;
}

.tool-btn:hover {
  color: #fff;
}

.timeline-track {
  position: relative;
  height: 40px;
  background: #181b26;
  border-radius: 6px;
  overflow: hidden;
}

.track-frames {
  display: flex;
  height: 100%;
  width: 100%;
}

.frame-thumb {
  flex: 1;
  border-right: 1px solid #272a3b;
  background: linear-gradient(135deg, rgba(124, 58, 237, 0.15), rgba(6, 182, 212, 0.15));
}

.playhead {
  position: absolute;
  top: 0;
  bottom: 0;
  width: 2px;
  background: #06b6d4;
  z-index: 10;
  pointer-events: none;
}

.playhead-handle {
  position: absolute;
  top: 0;
  left: -5px;
  width: 12px;
  height: 12px;
  background: #06b6d4;
  clip-path: polygon(0 0, 100% 0, 50% 100%);
}
</style>
```

---

## 8. Polymorphic Capital | Website & 3D (Behance)

- **URL**: [https://www.behance.net/gallery/226932315/Polymorphic-Capital-Website-3D](https://www.behance.net/gallery/226932315/Polymorphic-Capital-Website-3D?tracking_source=curated_galleries_ui-ux)
- **디자이너/스튜디오**: EDA (Easy Digital Agency), Andrei Gorskikh, Alexandr Belyaev, Vladislav Bogdanov, Aleksandr Nevolo
- **선호 포인트**: **3D 모핑 메탈릭/글래스 오브젝트 & 하이엔드 Web3/VC 웹 디자인**
- **특징 및 디자인 분석**:
  - **유기적 3D 모핑 & 크롬/글래스 질감(Organic 3D Chrome & Glass Dynamics)**: 다차원적인 깊이감과 미래지향적 분위기를 연출하는 메탈릭 크롬 구체 및 투명 굴절 3D 비주얼
  - **하이엔드 인스티튜셔널 VC & 핀테크 UX**: 기술적 신뢰도와 대담함을 동시에 전달하는 정교한 그리드 시스템, 데이터 지표 쇼케이스 및 볼드 타이포그래피
  - **스크롤 반응형 다차원 인터랙션**: 마우스 움직임과 스크롤 트랙에 반응해 시점(Perspective)과 조명이 유기적으로 변화하는 몰입형 인터랙션
  - **다크 코스믹 & 이리디센트 실버 팔레트**: 깊은 우주를 연상시키는 딥 블랙 바탕에 은은하게 반사되는 크롬 실버와 일렉트릭 블루 하이라이트

### 🎨 핵심 컬러 팔레트 (Color Palette)

| 구분 | 색상 코드 (HEX/RGBA) | 설명 |
| :--- | :--- | :--- |
| **Deep Cosmic Graphite** | `#08090C` | 무한한 깊이감의 메인 다크 베이스 |
| **Iridescent Chrome** | `#E2E8F0` / `#94A3B8` | 빛을 굴절시키는 메탈릭 크롬 광택 질감 |
| **Electric Web3 Blue** | `#3B82F6` | 기술 선도성을 표현하는 하이라이트 블루 |
| **Subtle Glass Border** | `rgba(255, 255, 255, 0.08)` | 정밀한 모듈 구분을 위한 1px 투명 경계선 |
| **High-Purity White** | `#FFFFFF` | 강력한 가독성의 볼드 헤드라인 텍스트 |

### 💡 3D 크롬 오브젝트 & VC 메트릭 카드 컴포넌트 예시 (3D Chrome & Capital Metric Card)

```html
<div class="vc-metric-card">
  <div class="card-glass-glow"></div>
  
  <div class="card-header">
    <span class="category-label">PORTFOLIO DEPLOYMENT // 2026</span>
    <span class="status-indicator">ACTIVE ALLOCATION</span>
  </div>

  <div class="visual-3d-wrapper">
    <!-- 크롬 모핑 오브젝트 시뮬레이션 -->
    <div class="chrome-sphere">
      <div class="chrome-reflection"></div>
    </div>
    <div class="floating-ring"></div>
  </div>

  <div class="metric-body">
    <div class="metric-row">
      <span class="metric-value">$120M+</span>
      <span class="metric-change">+34.2% YoY</span>
    </div>
    <h3 class="metric-title">Application-Centric Web3 Infrastructure</h3>
    <p class="metric-desc">
      Empowering visionary founders building scalable protocols with high-conviction capital and long-term ecosystem architecture.
    </p>
  </div>

  <div class="card-bottom">
    <a href="#" class="explore-btn">
      <span>View Investments</span>
      <span class="arrow">↗</span>
    </a>
  </div>
</div>

<style>
.vc-metric-card {
  position: relative;
  max-width: 460px;
  background: #0f1117;
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 20px;
  padding: 32px;
  display: flex;
  flex-direction: column;
  gap: 24px;
  overflow: hidden;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.6);
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  transition: border-color 0.3s, transform 0.3s;
}

.vc-metric-card:hover {
  border-color: rgba(59, 130, 246, 0.4);
  transform: translateY(-4px);
}

.card-glass-glow {
  position: absolute;
  top: -50px;
  right: -50px;
  width: 200px;
  height: 200px;
  background: radial-gradient(circle, rgba(59, 130, 246, 0.18) 0%, transparent 70%);
  filter: blur(40px);
  pointer-events: none;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-family: ui-monospace, "SF Mono", monospace;
  font-size: 0.72rem;
  letter-spacing: 0.06em;
}

.category-label {
  color: #94a3b8;
}

.status-indicator {
  color: #3b82f6;
  background: rgba(59, 130, 246, 0.1);
  padding: 3px 8px;
  border-radius: 4px;
  border: 1px solid rgba(59, 130, 246, 0.2);
}

.visual-3d-wrapper {
  position: relative;
  width: 100%;
  height: 180px;
  background: radial-gradient(circle at center, #161922 0%, #0c0d12 100%);
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.04);
}

/* 메탈릭 크롬 3D 구체 */
.chrome-sphere {
  position: relative;
  width: 90px;
  height: 90px;
  border-radius: 50%;
  background: radial-gradient(circle at 35% 30%, #ffffff 0%, #cbd5e1 25%, #475569 60%, #0f172a 100%);
  box-shadow: 
    0 15px 35px rgba(0, 0, 0, 0.6),
    inset -8px -8px 20px rgba(0, 0, 0, 0.8),
    inset 8px 8px 20px rgba(255, 255, 255, 0.9);
  animation: sphere-float 6s ease-in-out infinite alternate;
}

.chrome-reflection {
  position: absolute;
  top: 15%;
  left: 20%;
  width: 30px;
  height: 16px;
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.8) 0%, transparent 100%);
  border-radius: 50%;
  transform: rotate(-30deg);
}

.floating-ring {
  position: absolute;
  width: 140px;
  height: 60px;
  border: 2px solid rgba(59, 130, 246, 0.4);
  border-radius: 50%;
  transform: rotateX(70deg) rotateZ(20deg);
  box-shadow: 0 0 15px rgba(59, 130, 246, 0.3);
}

@keyframes sphere-float {
  0% { transform: translateY(0) scale(1); }
  100% { transform: translateY(-10px) scale(1.04); }
}

.metric-body {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.metric-row {
  display: flex;
  align-items: baseline;
  gap: 12px;
}

.metric-value {
  font-family: ui-monospace, "SF Mono", monospace;
  font-size: 2.2rem;
  font-weight: 700;
  color: #ffffff;
  letter-spacing: -0.02em;
}

.metric-change {
  font-size: 0.85rem;
  font-weight: 600;
  color: #10b981;
}

.metric-title {
  font-size: 1.2rem;
  font-weight: 600;
  color: #f8fafc;
  line-height: 1.35;
}

.metric-desc {
  font-size: 0.88rem;
  color: #94a3b8;
  line-height: 1.6;
}

.card-bottom {
  padding-top: 16px;
  border-top: 1px solid rgba(255, 255, 255, 0.06);
}

.explore-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  color: #f8fafc;
  text-decoration: none;
  font-size: 0.88rem;
  font-weight: 600;
  transition: color 0.2s;
}

.explore-btn .arrow {
  color: #3b82f6;
  font-size: 1.1rem;
  transition: transform 0.2s;
}

.explore-btn:hover {
  color: #3b82f6;
}

.explore-btn:hover .arrow {
  transform: translate(3px, -3px);
}
</style>
```

---

## 9. Kenko - Personal Trainer mobile App & Web (Behance)

- **URL**: [https://www.behance.net/gallery/221163687/Kenko-Personal-Trainer-mobile-App-Web](https://www.behance.net/gallery/221163687/Kenko-Personal-Trainer-mobile-App-Web?tracking_source=curated_galleries_ui-ux)
- **디자이너/스튜디오**: OrixCreative, Sajon Islam, Redwan Ahmed, Jahidul Islam
- **선호 포인트**: **클린 헬스케어/웰니스 벤토 그리드 & 영양/운동 데이터 비주얼라이저 UI**
- **특징 및 디자인 분석**:
  - **직관적인 건강 관리 & 식단 플래닝 UX(Wellness & Nutrition Dashboard)**: 칼로리, 탄단지 매크로 영양소, 운동 기록, 수분 섭취를 직관적으로 전달하는 모바일 & 웹 반응형 대시보드
  - **벤토 그리드(Bento Grid) 스타일 카드 모듈**: 부드러운 라운드 코너(Border-radius)와 깔끔한 여백, 정보 위계가 명확한 카드형 레이아웃
  - **활력 넘치는 에너제틱 컬러 팔레트**: 신선하고 건강한 무드를 주는 프레시 라임 그린, 액티브 오렌지, 청결한 소프트 그레이/화이트 베이스
  - **마이크로 인터랙션 & 데이터 링(Circular Progress)**: 성취감을 극대화하는 원형 프로그레스 링과 일자별 캘린더 스트립

### 🎨 핵심 컬러 팔레트 (Color Palette)

| 구분 | 색상 코드 (HEX) | 설명 |
| :--- | :--- | :--- |
| **Fresh Active Green** | `#10B981` | 건강, 식단 목표 달성을 나타내는 프레시 그린 |
| **Energetic Orange** | `#F97316` | 칼로리 버닝 및 운동 활동량 강조 오렌지 |
| **Deep Navy Charcoal** | `#0F172A` | 높은 가독성과 정돈된 느낌을 주는 메인 텍스트 |
| **Clean Light Surface** | `#F8FAFC` / `#FFFFFF` | 산뜻하고 청결한 느낌의 라이트 배경 |
| **Soft Border Slate** | `#E2E8F0` | 카드와 지표를 구분하는 1px 서브 보더 |

### 💡 헬스케어 벤토 그리드 & 칼로리 트래커 컴포넌트 예시 (Wellness Bento Card & Nutrition Tracker)

```html
<div class="kenko-bento-grid">
  <!-- 칼로리 & 영양소 요약 카드 -->
  <div class="bento-card calorie-card">
    <div class="card-head">
      <span class="card-badge">Daily Nutrition</span>
      <span class="date-tag">Today, 20 Aug</span>
    </div>
    
    <div class="calorie-visual">
      <div class="progress-circle">
        <div class="circle-inner">
          <span class="cal-number">1,840</span>
          <span class="cal-unit">kcal left</span>
        </div>
      </div>
      <div class="macro-list">
        <div class="macro-item">
          <span class="macro-dot protein"></span>
          <span class="macro-name">Protein</span>
          <span class="macro-val">120g / 140g</span>
        </div>
        <div class="macro-item">
          <span class="macro-dot carbs"></span>
          <span class="macro-name">Carbs</span>
          <span class="macro-val">180g / 220g</span>
        </div>
        <div class="macro-item">
          <span class="macro-dot fats"></span>
          <span class="macro-name">Fats</span>
          <span class="macro-val">45g / 60g</span>
        </div>
      </div>
    </div>
  </div>

  <!-- 추천 식단 카드 -->
  <div class="bento-card meal-card">
    <div class="meal-header">
      <span class="meal-type">Lunch Recommendation</span>
      <span class="calorie-tag">540 kcal</span>
    </div>
    <h4 class="meal-title">Grilled Salmon Quinoa Bowl</h4>
    <p class="meal-desc">Rich in Omega-3 & lean protein with avocado dressing.</p>
    <div class="meal-footer">
      <span class="cook-time">⏱️ 20 min</span>
      <button class="btn-log">+ Log Meal</button>
    </div>
  </div>
</div>

<style>
.kenko-bento-grid {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  gap: 20px;
  max-width: 680px;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}

.bento-card {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 20px;
  padding: 24px;
  box-shadow: 0 10px 25px rgba(15, 23, 42, 0.04);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 16px;
  transition: transform 0.2s, box-shadow 0.2s;
}

.bento-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 15px 35px rgba(15, 23, 42, 0.07);
}

.card-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.card-badge {
  font-size: 0.78rem;
  font-weight: 700;
  color: #10b981;
  background: rgba(16, 185, 129, 0.1);
  padding: 4px 10px;
  border-radius: 999px;
}

.date-tag {
  font-size: 0.78rem;
  color: #64748b;
  font-weight: 500;
}

.calorie-visual {
  display: flex;
  align-items: center;
  gap: 24px;
}

.progress-circle {
  width: 96px;
  height: 96px;
  border-radius: 50%;
  background: conic-gradient(#10b981 0% 70%, #f97316 70% 85%, #e2e8f0 85% 100%);
  display: flex;
  align-items: center;
  justify-content: center;
}

.circle-inner {
  width: 76px;
  height: 76px;
  border-radius: 50%;
  background: #ffffff;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.cal-number {
  font-size: 1.1rem;
  font-weight: 800;
  color: #0f172a;
}

.cal-unit {
  font-size: 0.65rem;
  color: #64748b;
  text-transform: uppercase;
}

.macro-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
  flex: 1;
}

.macro-item {
  display: flex;
  align-items: center;
  font-size: 0.8rem;
  gap: 8px;
}

.macro-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
}

.macro-dot.protein { background: #10b981; }
.macro-dot.carbs { background: #f97316; }
.macro-dot.fats { background: #3b82f6; }

.macro-name {
  color: #64748b;
  flex: 1;
}

.macro-val {
  color: #0f172a;
  font-weight: 600;
}

.meal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.meal-type {
  font-size: 0.78rem;
  color: #64748b;
  font-weight: 600;
}

.calorie-tag {
  font-size: 0.8rem;
  font-weight: 700;
  color: #f97316;
}

.meal-title {
  font-size: 1.05rem;
  font-weight: 700;
  color: #0f172a;
  margin-top: 4px;
}

.meal-desc {
  font-size: 0.82rem;
  color: #64748b;
  line-height: 1.5;
}

.meal-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 12px;
  border-top: 1px solid #f1f5f9;
}

.cook-time {
  font-size: 0.78rem;
  color: #64748b;
}

.btn-log {
  background: #0f172a;
  color: #ffffff;
  border: none;
  padding: 6px 14px;
  border-radius: 8px;
  font-size: 0.78rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-log:hover {
  background: #10b981;
}

@media (max-width: 640px) {
  .kenko-bento-grid {
    grid-template-columns: 1fr;
  }
}
</style>
```

---

## 10. Dialin AI - Business Phone & Chat System UI UX Design (Behance)

- **URL**: [https://www.behance.net/gallery/216977727/Dialin-AI-Business-Phone-Chat-System-UI-UX-Design](https://www.behance.net/gallery/216977727/Dialin-AI-Business-Phone-Chat-System-UI-UX-Design?tracking_source=curated_galleries_ui-ux)
- **디자이너/스튜디오**: Sajon Islam, OrixCreative, Redwan Ahmed
- **선호 포인트**: **비즈니스 AI 폰/콜 시스템 & 옴니채널 통화/채팅 대시보드 UI**
- **특징 및 디자인 분석**:
  - **엔터프라이즈 AI 텔레포니 대시보드(AI Telephony & Omnichannel UX)**: 실시간 비즈니스 통화, 문자 메시지, 주소록, AI 실시간 통화 스크립트(Transcript) 및 요약이 통합된 고밀도 3열 대시보드
  - **인콜(In-Call) 컨트롤 & 오디오 웨이브폼 패널**: 통화 중 녹음, 메모, AI 액션 아이템 추출, 전송(Transfer) 제어 바
  - **신뢰감 있는 모던 SaaS 팔레트**: 신뢰도 높은 코발트 블루와 성공 그린, 군더더기 없는 라이트 그레이 서피스
  - **명확한 상태 뱃지 & 실시간 알림**: 활성 통화 시간, 고객 감정 분석(Sentiment), 콜 라우팅 태그

### 🎨 핵심 컬러 팔레트 (Color Palette)

| 구분 | 색상 코드 (HEX) | 설명 |
| :--- | :--- | :--- |
| **Cobalt Blue Accent** | `#2563EB` | 통화 활성, 다이얼 패드, 주요 액션 버튼 |
| **Live Call Emerald** | `#10B981` | 실시간 연결됨(Active Call) 및 긍정 감정 지표 |
| **Deep Slate Text** | `#0F172A` | 전문적이고 높은 가독성의 메인 텍스트 |
| **Clean Light Surface** | `#F8FAFC` / `#FFFFFF` | 정돈된 인박스 및 콜 패널 배경 |
| **Divider Slate** | `#E2E8F0` | 모듈과 대화 목록을 분할하는 1px 보더 |

### 💡 실시간 AI 비즈니스 콜 패널 컴포넌트 예시 (Live In-Call AI Assistant Panel)

```html
<div class="dialin-call-panel">
  <!-- 상단 발신자 및 통화 상태 -->
  <div class="call-top-bar">
    <div class="caller-profile">
      <div class="caller-avatar">SJ</div>
      <div class="caller-meta">
        <h4 class="caller-name">Sophia Jenkins</h4>
        <span class="company-tag">Acme Corp • Enterprise Tier</span>
      </div>
    </div>
    <div class="call-timer-badge">
      <span class="live-blink"></span>
      <span class="time-count">04:18</span>
    </div>
  </div>

  <!-- AI 실시간 통화 트랜스크립트 & 인사이트 요약 -->
  <div class="ai-transcript-box">
    <div class="ai-header">
      <span class="ai-title">✨ Dialin Copilot • Live Summary</span>
      <span class="sentiment-pill positive">Sentiment: Positive (92%)</span>
    </div>
    <div class="transcript-snippet">
      <p class="transcript-line">
        <strong>Sophia:</strong> "We are looking to migrate 40 seats next month and need SOC2 compliance confirmation."
      </p>
    </div>
    <div class="suggested-actions">
      <span class="action-chip">📄 Send SOC2 Report</span>
      <span class="action-chip">📅 Book Tech Demo</span>
    </div>
  </div>

  <!-- 하단 인콜 컨트롤 바 -->
  <div class="call-controls-bar">
    <button class="control-circle-btn">🔇 Mute</button>
    <button class="control-circle-btn">⏸️ Hold</button>
    <button class="control-circle-btn">↗️ Transfer</button>
    <button class="control-circle-btn">📝 Notes</button>
    <button class="btn-end-call">End Call</button>
  </div>
</div>

<style>
.dialin-call-panel {
  max-width: 520px;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 18px;
  padding: 24px;
  box-shadow: 0 12px 35px rgba(15, 23, 42, 0.06);
  display: flex;
  flex-direction: column;
  gap: 20px;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}

.call-top-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: 16px;
  border-bottom: 1px solid #f1f5f9;
}

.caller-profile {
  display: flex;
  align-items: center;
  gap: 12px;
}

.caller-avatar {
  width: 44px;
  height: 44px;
  border-radius: 12px;
  background: linear-gradient(135deg, #2563eb, #38bdf8);
  color: #ffffff;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.95rem;
}

.caller-name {
  font-size: 1.05rem;
  font-weight: 700;
  color: #0f172a;
  margin: 0;
}

.company-tag {
  font-size: 0.75rem;
  color: #64748b;
}

.call-timer-badge {
  display: flex;
  align-items: center;
  gap: 6px;
  background: rgba(16, 185, 129, 0.1);
  padding: 6px 12px;
  border-radius: 999px;
  font-family: ui-monospace, "SF Mono", monospace;
  font-size: 0.8rem;
  font-weight: 700;
  color: #10b981;
}

.live-blink {
  width: 7px;
  height: 7px;
  background-color: #10b981;
  border-radius: 50%;
  animation: live-pulse 1.2s infinite;
}

@keyframes live-pulse {
  0%, 100% { opacity: 1; transform: scale(1); }
  50% { opacity: 0.4; transform: scale(0.85); }
}

.ai-transcript-box {
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.ai-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.ai-title {
  font-size: 0.8rem;
  font-weight: 700;
  color: #2563eb;
}

.sentiment-pill.positive {
  font-size: 0.72rem;
  color: #10b981;
  font-weight: 600;
}

.transcript-snippet {
  font-size: 0.85rem;
  color: #334155;
  line-height: 1.5;
}

.suggested-actions {
  display: flex;
  gap: 8px;
  margin-top: 4px;
}

.action-chip {
  font-size: 0.75rem;
  font-weight: 600;
  color: #2563eb;
  background: #ffffff;
  border: 1px solid #cbd5e1;
  padding: 5px 10px;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.2s;
}

.action-chip:hover {
  background: #2563eb;
  color: #ffffff;
  border-color: #2563eb;
}

.call-controls-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding-top: 8px;
}

.control-circle-btn {
  flex: 1;
  background: #f1f5f9;
  border: 1px solid #e2e8f0;
  color: #334155;
  padding: 10px 4px;
  border-radius: 10px;
  font-size: 0.75rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.control-circle-btn:hover {
  background: #e2e8f0;
}

.btn-end-call {
  background: #ef4444;
  color: #ffffff;
  border: none;
  padding: 10px 16px;
  border-radius: 10px;
  font-size: 0.8rem;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-end-call:hover {
  background: #dc2626;
}
</style>
```

---

## 11. JIII ATELIER (GDWEB & https://jiii-atelier.com/)

- **URL**: [https://jiii-atelier.com/](https://jiii-atelier.com/) (GDWEB 수상작: [GDWEB 링크](https://www.gdweb.co.kr/sub/view.asp?displayrow=60&Txt_key=all&Txt_word=&Txt_agnumber=&Txt_fgbn=23&Txt_bcode1=&Txt_gbflag=&Txt_bcode2=&Txt_bcode3=&Txt_bcode4=&Txt_bcode5=&Page=2&str_no=25432))
- **디자이너/스튜디오**: Yumi Nakaji (JIII ATELIER)
- **선호 포인트**: **아틀리에/공방 특유의 섬세한 여백미 & 핸드메이드 감성 스토리텔링 UI**
- **특징 및 디자인 분석**:
  - **공방(Atelier) 감성의 슬로우 웹 인터페이스**: 손으로 빚어낸 듯한 정갈한 드로잉 감각, 우아한 세리프/명조 서체와 차분한 에디토리얼 레이아웃
  - **자연스러운 웜 크림 & 어스톤 팔레트**: 목화와 종이 질감이 느껴지는 따뜻한 베이지 아이보리, 깊이 있는 먹색(Ink Charcoal), 부드러운 오커 브라운
  - **절제된 여백과 부드러운 텍스트 인터랙션**: 마우스 호버 시 텍스트 아래로 부드럽게 그어지는 감성 언더라인 및 유기적인 페이드 애니메이션
  - **플로뜰리에와의 강력한 시너지**: '플로뜰리에(Atelier)'의 공방 철학과 소창 섬유의 따뜻한 손맛, 가사 명상 리추얼을 표현하기에 가장 이상적인 웹 레퍼런스

### 🎨 핵심 컬러 팔레트 (Color Palette)

| 구분 | 색상 코드 (HEX) | 설명 |
| :--- | :--- | :--- |
| **Warm Atelier Cream** | `#FAF7F2` / `#F7F4EC` | 한지/순면 목화 본연의 숨결이 느껴지는 따뜻한 캔버스 |
| **Ink Charcoal** | `#2B2B2B` | 종이에 스며든 잉크처럼 깊고 단정한 메인 타이포 |
| **Ochre Sand Brown** | `#A88B68` / `#C4A47C` | 공방의 원목 가구와 대지의 결을 닮은 서브 포인트 |
| **Soft Terracotta Rose** | `#D98880` | 식물의 생명력과 온기를 전하는 살구/로즈 포인트 |
| **Linen Border** | `#E8E2D5` | 종이 단면처럼 자연스러운 1px 모듈 구분선 |

### 💡 감성 아틀리에 스토리텔링 카드 컴포넌트 예시 (Sensory Atelier Craft Card)

```html
<div class="atelier-story-card">
  <div class="card-visual">
    <span class="category-badge">Craft Atelier • 01</span>
    <div class="image-box">
      <div class="image-inner"></div>
    </div>
  </div>
  <div class="card-content">
    <span class="sub-label">THE ART OF SLOW RITUAL</span>
    <h3 class="story-title">시간의 결을 품은<br>소창 공방의 손길</h3>
    <p class="story-desc">
      기계로 빠르게 찍어내는 대신, 한 올 한 올 숨결을 불어넣습니다.
      당신의 살결과 닿는 매일의 의식이 더 다정하고 온전해지도록.
    </p>
    <a href="#" class="atelier-link">
      <span>Explore Story</span>
      <span class="arrow-line">→</span>
    </a>
  </div>
</div>

<style>
.atelier-story-card {
  max-width: 640px;
  background: #FAF7F2;
  border: 1px solid #E8E2D5;
  border-radius: 20px;
  padding: 32px;
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 28px;
  font-family: "Shippori Mincho", "Noto Sans KR", serif;
  box-shadow: 0 12px 35px rgba(43, 43, 43, 0.04);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.atelier-story-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 18px 45px rgba(43, 43, 43, 0.08);
}

.card-visual {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.category-badge {
  font-family: -apple-system, sans-serif;
  font-size: 0.75rem;
  font-weight: 700;
  color: #A88B68;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

.image-box {
  width: 100%;
  aspect-ratio: 4 / 5;
  background: #EAE2D5;
  border-radius: 12px;
  overflow: hidden;
  position: relative;
}

.image-inner {
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, #EAE2D5 0%, #D8CFC0 100%);
  transition: transform 0.6s ease;
}

.atelier-story-card:hover .image-inner {
  transform: scale(1.05);
}

.card-content {
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 14px;
}

.sub-label {
  font-family: -apple-system, sans-serif;
  font-size: 0.72rem;
  font-weight: 700;
  color: #D98880;
  letter-spacing: 0.08em;
}

.story-title {
  font-size: 1.35rem;
  font-weight: 600;
  color: #2B2B2B;
  line-height: 1.45;
  letter-spacing: -0.02em;
}

.story-desc {
  font-family: -apple-system, "Noto Sans KR", sans-serif;
  font-size: 0.86rem;
  color: #66615B;
  line-height: 1.7;
}

.atelier-link {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-family: -apple-system, sans-serif;
  font-size: 0.85rem;
  font-weight: 700;
  color: #2B2B2B;
  text-decoration: none;
  margin-top: 8px;
  position: relative;
  width: fit-content;
}

.atelier-link .arrow-line {
  transition: transform 0.2s ease;
}

.atelier-link:hover .arrow-line {
  transform: translateX(4px);
}
</style>
```







