# 한울디자인 반응형 웹사이트 및 Admin 시스템 구축 제안서

## Step 1: 프로젝트 디렉토리 구조 제안 (Next.js & FastAPI)

### Frontend: Next.js 14+ (App Router)
```text
frontend/
├── src/
│   ├── app/                    # App Router 기반 페이지 (Server Components 위주)
│   │   ├── (client)/           # 사용자 뷰 (Route Group)
│   │   │   ├── portfolio/      # 포트폴리오 갤러리 페이지
│   │   │   ├── order/          # 커스텀 오더 폼 페이지
│   │   │   ├── layout.tsx      # 클라이언트 공통 레이아웃
│   │   │   └── page.tsx        # 메인 페이지
│   │   ├── (admin)/            # 관리자 뷰 (Route Group)
│   │   │   ├── dashboard/      # 대시보드
│   │   │   ├── crm/            # 문의 내역 관리
│   │   │   ├── cms/            # 포트폴리오 관리
│   │   │   └── layout.tsx      # 관리자 공통 레이아웃 (Admin Auth)
│   │   ├── api/                # Next.js Route Handlers (BFF 용도 또는 Webhook 처리)
│   │   ├── globals.css         # 글로벌 스타일 (Tailwind 설정 포함)
│   │   └── layout.tsx          # Root 레이아웃 (Provider, Font, Meta 등)
│   ├── components/             # 재사용 가능한 UI 컴포넌트
│   │   ├── ui/                 # 버튼, 인풋 등 공통 UI (Atomic Components)
│   │   ├── layout/             # Header, Footer 등 레이아웃 컴포넌트
│   │   ├── home/               # 메인 페이지 전용 컴포넌트 (Hero, CurationSlide 등)
│   │   ├── portfolio/          # 포트폴리오 전용 컴포넌트 (Grid, Lightbox 등)
│   │   └── order/              # 커스텀 오더 전용 컴포넌트 (StepForm 등)
│   ├── lib/                    # 유틸리티 함수 (API 클라이언트, 포맷터 등)
│   ├── hooks/                  # Custom Hooks (React Query, Intersection Observer 등)
│   ├── store/                  # 전역 상태 관리 (Zustand)
│   └── types/                  # TypeScript 타입 정의
├── public/                     # 정적 에셋 (폰트, 이미지, 파비콘)
├── tailwind.config.ts          # Tailwind CSS 설정 (디자인 시스템 적용)
└── next.config.mjs             # Next.js 설정 (Next/Image 도메인 등)
```

### Backend: FastAPI
```text
backend/
├── app/
│   ├── api/                    # API 라우터 (v1 등 버저닝)
│   │   ├── v1/
│   │   │   ├── endpoints/      # 각 도메인별 API 엔드포인트
│   │   │   │   ├── auth.py
│   │   │   │   ├── orders.py   # 커스텀 오더 API
│   │   │   │   └── portfolios.py
│   │   │   └── router.py       # API 라우터 통합
│   ├── core/                   # 핵심 설정 및 보안
│   │   ├── config.py           # 환경변수 로드 및 Pydantic BaseSettings 설정
│   │   ├── security.py         # JWT, 패스워드 해싱
│   │   └── exceptions.py       # 전역 예외 처리 (Error Handling)
│   ├── db/                     # 데이터베이스 관련
│   │   ├── base.py             # SQLAlchemy Declarative Base
│   │   └── session.py          # DB 세션 생성 및 의존성 주입
│   ├── models/                 # SQLAlchemy 모델 (DB 스키마)
│   │   ├── user.py
│   │   ├── order.py            # CustomOrder 모델
│   │   └── portfolio.py
│   ├── schemas/                # Pydantic 모델 (요청/응답 검증)
│   │   ├── order.py            # OrderCreate, OrderResponse 등
│   │   └── token.py
│   ├── services/               # 비즈니스 로직 및 외부 서비스 연동
│   │   ├── order_service.py    # 오더 관련 로직 (BackgroundTasks 포함)
│   │   └── s3_service.py       # S3 파일 업로드 서비스
│   └── main.py                 # FastAPI 애플리케이션 진입점
├── alembic/                    # DB 마이그레이션 (Alembic)
├── requirements.txt            # 패키지 의존성
└── Dockerfile                  # FastAPI 도커파일
```

## Step 2: Custom Order 데이터베이스 스키마 및 Pydantic 모델 정의

### 1. PostgreSQL 스키마 (SQLAlchemy 모델)
`backend/app/models/order.py`

```python
import enum
from sqlalchemy import Column, Integer, String, Text, Enum, DateTime, JSON
from sqlalchemy.sql import func
from app.db.base import Base

class OrderStatus(str, enum.Enum):
    PENDING = "접수대기"
    REVIEWING = "검토중"
    IN_PROGRESS = "제작중"
    COMPLETED = "배송완료"
    CANCELED = "취소됨"

class SpaceType(str, enum.Enum):
    RESIDENTIAL = "주거"
    OFFICE = "사무"
    PUBLIC = "관공서"
    OTHER = "기타"

class CustomOrder(Base):
    __tablename__ = "custom_orders"

    id = Column(Integer, primary_key=True, index=True)
    customer_name = Column(String(100), nullable=False)
    contact_info = Column(String(100), nullable=False)  # 연락처 (전화번호 또는 이메일)
    space_type = Column(Enum(SpaceType), nullable=False)
    wood_type = Column(String(100), nullable=False)     # 수종
    size_dimensions = Column(String(255), nullable=False) # 사이즈 (W x D x H)
    additional_requests = Column(Text, nullable=True)     # 추가 요청사항

    # 첨부 이미지 URL 배열 (S3 등)
    attachment_urls = Column(JSON, default=[])

    # 관리자 영역
    status = Column(Enum(OrderStatus), default=OrderStatus.PENDING, nullable=False)
    admin_memo = Column(Text, nullable=True)

    # 메타데이터
    created_at = Column(DateTime(timezone=True), server_default=func.now())
    updated_at = Column(DateTime(timezone=True), onupdate=func.now())
```

### 2. Pydantic 모델 (Schemas)
`backend/app/schemas/order.py`

```python
from pydantic import BaseModel, Field, HttpUrl
from typing import List, Optional
from datetime import datetime
from app.models.order import OrderStatus, SpaceType

# 공통 속성
class CustomOrderBase(BaseModel):
    customer_name: str = Field(..., example="홍길동", description="고객 이름")
    contact_info: str = Field(..., example="010-1234-5678", description="연락처")
    space_type: SpaceType = Field(..., example=SpaceType.RESIDENTIAL)
    wood_type: str = Field(..., example="월넛(호두나무)", description="원하는 수종")
    size_dimensions: str = Field(..., example="W 1800 x D 800 x H 750", description="예상 사이즈")
    additional_requests: Optional[str] = Field(None, description="추가 요청사항")
    attachment_urls: Optional[List[HttpUrl]] = Field(default=[], description="첨부 이미지 URL 목록")

# 생성 요청 시 사용하는 모델 (Client -> API)
class CustomOrderCreate(CustomOrderBase):
    pass

# 상태 업데이트 시 사용하는 모델 (Admin -> API)
class CustomOrderUpdate(BaseModel):
    status: Optional[OrderStatus] = None
    admin_memo: Optional[str] = None

# 응답 시 사용하는 모델 (API -> Client/Admin)
class CustomOrderResponse(CustomOrderBase):
    id: int
    status: OrderStatus
    admin_memo: Optional[str]
    created_at: datetime
    updated_at: Optional[datetime]

    class Config:
        from_attributes = True # ORM 모드 지원 (v2에서는 from_attributes)
```

## Step 3: 핵심 UI 컴포넌트 코드 작성 (Hero & Portfolio Grid)

디자인 시스템인 'Warm Minimalism' (Colors: `#F9F8F6`, `#3E2723`, `#D2B48C` / Font: Pretendard)을 반영한 Next.js 클라이언트 컴포넌트 코드입니다.
(Tailwind 설정 파일 `tailwind.config.ts`에 `warmWhite: '#F9F8F6'`, `darkWalnut: '#3E2723'`, `sandBeige: '#D2B48C'`가 등록되어 있다고 가정합니다.)

### 1. Hero 컴포넌트 (Full-width & 애니메이션)
`frontend/src/components/home/Hero.tsx`

```tsx
'use client';

import React from 'react';
import { motion } from 'framer-motion';
import Image from 'next/image';
import { ArrowRight } from 'lucide-react';

export default function Hero() {
  return (
    <section className="relative w-full h-screen min-h-[600px] flex items-center justify-center overflow-hidden bg-warmWhite">
      {/* 백그라운드 이미지 */}
      <div className="absolute inset-0 z-0">
        <Image
          src="/images/hero-bg.jpg" // 실제 에셋 경로 필요
          alt="한울디자인 장인정신 가구"
          fill
          priority
          className="object-cover opacity-80"
          sizes="100vw"
        />
        {/* 부드러운 오버레이 그라디언트 */}
        <div className="absolute inset-0 bg-gradient-to-t from-darkWalnut/60 to-transparent"></div>
      </div>

      {/* 히어로 콘텐츠 */}
      <div className="relative z-10 container mx-auto px-6 flex flex-col items-center text-center text-warmWhite">
        <motion.h1
          initial={{ opacity: 0, y: 30 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.8, ease: "easeOut" }}
          className="font-pretendard font-bold text-4xl md:text-6xl lg:text-7xl mb-6 tracking-tight text-[#F9F8F6]"
        >
          장인정신, <br className="md:hidden" /> 공간에 머물다
        </motion.h1>

        <motion.p
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.8, delay: 0.2, ease: "easeOut" }}
          className="font-pretendard text-lg md:text-xl lg:text-2xl mb-10 max-w-2xl leading-relaxed text-[#F9F8F6]/90"
        >
          따뜻한 나무의 결을 살려 당신만의 고유한 일상을 디자인합니다.
          한울디자인의 미니멀리즘 철학을 만나보세요.
        </motion.p>

        <motion.button
          initial={{ opacity: 0, scale: 0.9 }}
          animate={{ opacity: 1, scale: 1 }}
          transition={{ duration: 0.5, delay: 0.4 }}
          className="group flex items-center gap-2 bg-sandBeige text-darkWalnut px-8 py-4 rounded-full font-bold hover:bg-darkWalnut hover:text-sandBeige transition-colors duration-300"
        >
          포트폴리오 감상하기
          <ArrowRight className="w-5 h-5 group-hover:translate-x-1 transition-transform" />
        </motion.button>
      </div>
    </section>
  );
}
```

### 2. Portfolio Grid 컴포넌트 (Lazy Loading & 카테고리 필터)
`frontend/src/components/portfolio/PortfolioGrid.tsx`

```tsx
'use client';

import React, { useState } from 'react';
import { motion, AnimatePresence } from 'framer-motion';
import Image from 'next/image';

type Category = '전체' | '주거' | '사무' | '관공서';

interface PortfolioItem {
  id: string;
  title: string;
  category: Category;
  imageUrl: string;
}

const DUMMY_PORTFOLIO: PortfolioItem[] = [
  { id: '1', title: '서초동 프라이빗 라운지', category: '주거', imageUrl: '/images/port-1.jpg' },
  { id: '2', title: '스타트업 공유 오피스', category: '사무', imageUrl: '/images/port-2.jpg' },
  { id: '3', title: '시립 도서관 열람실', category: '관공서', imageUrl: '/images/port-3.jpg' },
  { id: '4', title: '미니멀 다이닝 테이블', category: '주거', imageUrl: '/images/port-4.jpg' },
  { id: '5', title: '임원실 월넛 데스크', category: '사무', imageUrl: '/images/port-5.jpg' },
  { id: '6', title: '주민센터 휴게공간', category: '관공서', imageUrl: '/images/port-6.jpg' },
];

const CATEGORIES: Category[] = ['전체', '주거', '사무', '관공서'];

export default function PortfolioGrid() {
  const [activeCategory, setActiveCategory] = useState<Category>('전체');

  const filteredItems = activeCategory === '전체'
    ? DUMMY_PORTFOLIO
    : DUMMY_PORTFOLIO.filter(item => item.category === activeCategory);

  return (
    <section className="w-full py-20 bg-warmWhite text-darkWalnut">
      <div className="container mx-auto px-6">
        <div className="text-center mb-12">
          <h2 className="font-pretendard font-bold text-3xl md:text-4xl mb-4">선택받은 공간들</h2>
          <p className="font-pretendard leading-relaxed text-darkWalnut/70">
            한울디자인의 철학이 담긴 최신 작업물입니다.
          </p>
        </div>

        {/* 필터 버튼들 */}
        <div className="flex flex-wrap justify-center gap-4 mb-12">
          {CATEGORIES.map(category => (
            <button
              key={category}
              onClick={() => setActiveCategory(category)}
              className={`px-6 py-2 rounded-full font-pretendard transition-all duration-300 ${
                activeCategory === category
                  ? 'bg-darkWalnut text-warmWhite'
                  : 'bg-transparent border border-darkWalnut/20 text-darkWalnut hover:border-sandBeige hover:bg-sandBeige/10'
              }`}
            >
              {category}
            </button>
          ))}
        </div>

        {/* 포트폴리오 그리드 */}
        <motion.div
          layout
          className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8"
        >
          <AnimatePresence>
            {filteredItems.map(item => (
              <motion.div
                key={item.id}
                layout
                initial={{ opacity: 0, scale: 0.9 }}
                animate={{ opacity: 1, scale: 1 }}
                exit={{ opacity: 0, scale: 0.9 }}
                transition={{ duration: 0.4 }}
                className="group relative aspect-[4/3] overflow-hidden rounded-lg bg-gray-200 cursor-pointer shadow-md hover:shadow-xl"
              >
                {/* Lazy Loading 지원 Next/Image */}
                <Image
                  src={item.imageUrl}
                  alt={item.title}
                  fill
                  sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
                  className="object-cover transition-transform duration-700 group-hover:scale-105"
                  loading="lazy"
                />

                {/* Hover Overlay */}
                <div className="absolute inset-0 bg-darkWalnut/40 opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex flex-col justify-end p-6">
                  <span className="text-sandBeige font-pretendard text-sm font-semibold mb-1">
                    {item.category}
                  </span>
                  <h3 className="text-warmWhite font-pretendard text-xl font-bold">
                    {item.title}
                  </h3>
                </div>
              </motion.div>
            ))}
          </AnimatePresence>
        </motion.div>
      </div>
    </section>
  );
}
```