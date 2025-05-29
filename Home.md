# 🧭 Never End Maze Wiki

## 📌 목차

- [1. Overview](Home)
- [2. Getting Started](Getting-Started)
- [3. Usage](Usage)
- [4. Project Structure](Project-Structure)
- [5. Architecture](Architecture)
- [6. License](License)
- [7. Changelog](Changelog)
- [8. References](References)
- [9. Roadmap](Roadmap)
- [10. Demo](Demo)


# Never End Maze

## 1. Overview (개요)

**프로젝트 이름**: Never End Maze

**목적**:  
겉보기엔 단순한 미로 게임처럼 보이지만, 한 미로를 탈출하면 또 다른 미로가 생성되어 계속해서 게임이 이어집니다. 이는 '끝은 또 다른 시작일 수 있다'는 철학적 메시지를 담고 있으며, 그래서 이름을 'Never End Maze'로 지었습니다.

**배경**:  
오픈소스소프트웨어 강의에서 GitHub의 오픈소스를 활용해 나만의 프로그램을 만드는 프로젝트의 일환으로 개발하였습니다.

**주요 기능**:
- 난이도 설정 기능 (쉬움/보통/어려움)
- 미로 맵 랜덤 생성
- 1인칭 ↔ 3인칭 시점 전환
- 플레이어 조작 기능 (WASD)
- 직관적인 미로 UI

**참고 오픈소스**:  
Maze Generator by oppenheimj  
🔗 https://github.com/oppenheimj/maze-generator

**대상 사용자**:  
게임을 좋아하는 일반 사용자

---

## 2. Getting Started (시작하기)

**필수 조건 / 개발 환경**:
- Java 17.0.14 이상

**설치 및 실행 방법**:
1. 본 저장소를 클론합니다.
2. IntelliJ, Eclipse, VSCode 등 자바 IDE로 프로젝트를 엽니다.
3. `ImageUtil.java` 파일에서 `MazeImage` 폴더의 경로를 설정합니다.
4. `Main.java` 파일을 실행합니다.

---

## 3. Usage (사용법)

**실행 순서**:
1. `Main.java` 실행 시 난이도 설정 화면이 표시됩니다.
2. 원하는 난이도를 선택하면 미로가 생성되며 1인칭 시점으로 게임이 시작됩니다.
3. 조작법:
   - 앞으로: `W`
   - 뒤로: `S`
   - 왼쪽: `A`
   - 오른쪽: `D`
4. 시점 전환: `M` 키를 눌러 1인칭 ↔ 3인칭 시점 전환

**게임 화면 예시**:
- 난이도 설정 화면
- 1인칭 시점 화면
- 3인칭 미로 전체 시점

---

## 4. Project Structure (프로젝트 구조)
/NeverEndMaze
     ├── Main.java // 전체 실행 및 연계 파일
├── DifficultyPanel.java // 난이도 선택 UI
├── ImageUtil.java // 1인칭 시점 이미지 로드
├── MazeAnalyzer.java // 플레이어 위치 기반 미로 분석
├── MazeGame.java // 게임 UI 인터페이스
├── MazeGenerator.java // 미로 랜덤 생성 알고리즘
├── Node.java // 미로 노드 정의
└── MazeImage/ // 1인칭 시점 이미지 리소스
├── +.png
├── deadend.png
├── left.png
├── right.png
├── T.png
├── t_right.png
├── t_left.png
├── up.png
└── wall.png

---

## 5. Architecture (아키텍처 설명)

**시스템 흐름**:
1. 난이도 설정
2. 미로맵 랜덤 생성
3. 게임 시작
4. 플레이어 조작 및 시점 전환
5. 도착 시 메시지 출력 → 게임 종료

**주요 컴포넌트 관계**:
- `Main` → `MazeGenerator`: 게임 실행 및 난이도 설정 호출
- `MazeGenerator` → `DifficultyPanel`: 난이도에 따른 미로 생성
- `DifficultyPanel` → `MazeGame`: 생성된 미로를 UI에 연결
- `ImageUtil` → `MazeGame`: 이미지 파일 로드

---

## 6. License (라이선스)

- 본 프로젝트는 별도의 라이선스를 적용하지 않았습니다.
- 참고한 오픈소스도 라이선스가 명시되어 있지 않습니다.

---

## 7. Changelog (변경 로그)

| 버전 | 변경 사항 |
|------|------------|
| v1   | 오픈소스를 그대로 가져옴 |
| v2   | 출력창 미로 가시성 향상 |
| v3   | 출력창에서 실제 조작 가능한 게임 구현 |
| v4   | UI 추가로 그래픽 미로 게임 구현 |
| v5   | 미로맵 형태를 정사각형으로 변경 |
| v6   | 플레이어 외형에 방향성(삼각형) 추가 |
| v7   | 난이도 설정 기능 추가 |
| v8   | 1인칭 시점 이미지 적용 |
| v9   | 미로맵과 1인칭 이미지 매칭 |
| v10  | 벽 충돌 시 벽 이미지 표시 기능 추가 (최종 완성본) |

---

## 8. References (참고자료)

- Maze Generator GitHub 오픈소스  
  🔗 https://github.com/oppenheimj/maze-generator

---

## 9. Roadmap (향후 개발 계획)

- Android 앱 버전 개발
- 온라인 리더보드 연동 기능
- 세이브/로드 기능 추가 (중간 진행 이어서 하기)
- 탈출 시간 측정 및 순위 기능 구현

---

## 10. Demo (데모 영상)

[![Never End Maze 데모 영상](http://img.youtube.com/vi/6zk3PNmvDEs/0.jpg)](https://youtu.be/6zk3PNmvDEs)

→ 영상 클릭 시 유튜브에서 바로 보기 가능

---


