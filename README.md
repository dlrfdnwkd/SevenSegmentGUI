<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.svg">
  <img src="docs/images/banner-light.svg" alt="7세그먼트 표시기. 논리 게이트로 숫자를 켜는 화면. Java · JavaFX" width="100%">
</picture>

# 7세그먼트 표시기

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![JavaFX](https://img.shields.io/badge/JavaFX-4B5563?style=flat-square)

0과 1 네 개(D, C, B, A)를 넣으면 전자시계처럼 숫자를 보여 주는 화면 프로그램입니다. 2018년에 만들었습니다. 결과를 `if`로 고르지 않고, **AND, OR, NOT, XOR 게이트를 클래스로 만들어** 논리 회로의 식대로 계산합니다.

## 동작
1. A(가장 작은 자리)부터 D까지 0 또는 1을 넣습니다. 숫자 5라면 D=0, C=1, B=0, A=1입니다.
2. 일곱 조각(a~g)마다 정해진 논리식을 계산합니다.
3. 결과가 **0이면 빨간색(켜짐)**, 1이면 회색(꺼짐)이 됩니다.

## 구조

| 폴더 | 하는 일 |
|---|---|
| `model/` | 게이트 `And`, `Or`, `NotGate`, `Xor` |
| `controller/` | 시작점 `Main`, 입력을 받아 조각을 칠하는 `MainController` |
| `view/Main.fxml` | 화면 배치 |

## 실행
이클립스 프로젝트입니다. JavaFX가 들어 있는 JDK 8에서 `controller.Main`을 실행합니다. JDK 11부터는 JavaFX를 따로 더해야 합니다.

## 알아 둘 점
0과 1이 아닌 값이나 빈칸은 걸러 내지 않습니다.
