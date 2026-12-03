# SeungJunO

모바일시스템공학을 전공하며 Embedded SW와 System SW 개발을 준비하고 있습니다. C로 CPU 명령어 처리와 캐시 동작을 모델링하는 컴퓨터구조 과제를 수행했고, Cloud와 Backend 관련 기술도 경험했습니다.

## 대표 프로젝트

| 프로젝트 | 확인할 수 있는 내용 |
| --- | --- |
| [DKU Festival](https://github.com/dkufestival/dkufestival) | 단국대학교 축제 주점 운영을 위한 QR 입장과 실시간 채팅 웹 서비스입니다. 공개 저장소에서 Express, Socket.IO, Sequelize/MySQL, Railway 배포 구성을 확인할 수 있습니다. |
| [Autodrop](https://github.com/SeungJunO/Autodrop) | Java 기반 Android 프로젝트입니다. `MainActivity`에서 화면 레이아웃을 연결하고 시스템 바의 인셋을 반영합니다. |
| [Pacman](https://github.com/SeungJunO/Pacman) | Java Swing 기반 미로 게임입니다. `GamePanel`에서 키보드 입력을 연결하고, Swing 타이머로 충돌 검사와 화면 갱신을 수행하며, 몬스터 동작을 별도 스레드에서 실행합니다. |

DKU Festival에서는 Express 백엔드 초기 구조와 관리자·공지·테이블 API 기반을 작업했습니다. 이후 게임 세션의 DB 저장과 Socket.IO 이벤트를 연동했고, 룰렛·핀볼 재접속 동기화와 핀볼 시뮬레이션의 서버 측 처리를 구현했습니다. [백엔드 기반](https://github.com/dkufestival/dkufestival/commit/b3b4e870951d1efa0fecb6a682bb7a1462fad5b1) · [게임 연동](https://github.com/dkufestival/dkufestival/commit/ea54267c06caf025f8ab125bce0df24dbca1937d) · [재접속 동기화](https://github.com/dkufestival/dkufestival/commit/904b1d5976a5b7db76ca4b385c9e82315c08a6e7) · [핀볼 시뮬레이션](https://github.com/dkufestival/dkufestival/commit/5f8609f5b8740ed6d64ee74db59459fa507a03c0)

컴퓨터구조 과제에서는 단일 사이클 MIPS 기능 시뮬레이터, 5단계 파이프라인 에뮬레이터, LRU 데이터 캐시 시뮬레이터를 구현했습니다. [MIPS 컴퓨터구조 포트폴리오](https://github.com/SeungJunO/MIPS)

## 기술 스택

- **C** — 컴퓨터구조 과제에서 MIPS 파이프라인 에뮬레이터와 캐시 시뮬레이터 작성
- **Node.js, Express, Socket.IO, Sequelize/MySQL** — [DKU Festival의 백엔드 의존성](https://github.com/dkufestival/dkufestival/blob/main/backend/package.json)
- **Java, AndroidX** — [Autodrop의 화면 초기화 코드](https://github.com/SeungJunO/Autodrop/blob/main/app/src/main/java/kr/ac/dankook/autoinfo/MainActivity.java)
- **Java, Swing, AWT** — [Pacman의 게임 패널과 이벤트 처리 코드](https://github.com/SeungJunO/Pacman/blob/main/src/javaproject/GamePanel.java)

## 성과

- TOPCIT 695점 · Level 4
- 2025 대학혁신지원사업 혁신방향 제안 공모전 대상
