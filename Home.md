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
'''├── +.png'''
      ├── deadend.png
      ├── left.png
      ├── right.png
      ├── T.png
      ├── t_right.png
      ├── t_left.png
      ├── up.png
      └── wall.png

