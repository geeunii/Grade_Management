# 학생 성적 관리 시스템

자바 파일 입출력과 직렬화를 활용한 학생 성적 관리 프로그램입니다.

## 프로젝트 소개

이 프로젝트는 학생들의 성적 정보를 입력받아 관리하고, 파일로 저장하여 데이터를 영구적으로 보관할 수 있는 콘솔 기반 자바 애플리케이션입니다. 객체 직렬화(Serialization)를 사용해 데이터를 파일에 저장하고 불러오며, 컬렉션 프레임워크를 활용해 데이터를 정렬하고 관리합니다.

## 주요 기능

### 1. 학생 정보 입력 및 저장 📝
- 학생 이름과 4과목(국어, 영어, 수학, 과학) 점수 입력
- 입력된 데이터는 `student.dat` 파일에 자동 저장
- 프로그램 재실행 시 기존 데이터를 자동으로 불러와서 이어서 작업 가능

### 2. 데이터 유효성 검사 ✅
- **점수 범위 검사**: 0~100 사이의 정수만 허용
- **이름 중복 검사**: 동일한 이름의 학생은 등록 불가
- **숫자 형식 검사**: 점수 입력 시 문자 입력 방지

### 3. 자동 통계 계산 📊
- 총점: 4과목 점수의 합계
- 평균: 총점 ÷ 4 (소수점 첫째 자리까지)
- 학점: A(90점 이상), B(80점 이상), C(70점 이상), D(60점 이상), F(60점 미만)

### 4. 성적 조회 및 정렬 🔍
- 저장된 학생 정보를 평균 점수 기준으로 오름차순 정렬하여 출력
- 순위와 함께 전체 성적표 형태로 보기 좋게 표시

### 5. 정렬 결과 파일 저장 💾
- 평균 점수로 정렬된 결과를 `orderByAvg.dat` 파일로 별도 저장
- 평균이 같을 경우 이름 사전순으로 2차 정렬

## 기술 스택

- **언어**: Java
- **라이브러리**: Lombok (getter 자동 생성)
- **주요 기술**:
  - 객체 직렬화(Serializable)
  - 파일 입출력(ObjectInputStream/ObjectOutputStream)
  - 컬렉션 프레임워크(HashMap, ArrayList, TreeSet)
  - Comparator와 람다식을 활용한 정렬

## 프로젝트 구조

```
Grade_Management/
├── Student.java              # 학생 정보를 담는 도메인 클래스
├── StudentInput.java         # 학생 정보 입력 및 저장
├── StudentOutput.java        # 학생 정보 조회 및 출력
├── SortedStudent.java        # 정렬된 결과 파일 저장
└── Temp/
    ├── student.dat          # 학생 정보 저장 파일
    └── orderByAvg.dat       # 정렬된 결과 저장 파일
```

## 클래스 설명

### 📌 Student.java
학생 한 명의 정보를 담는 **도메인 클래스**입니다.

**주요 필드**:
- `name`: 학생 이름
- `record`: 4과목 점수 리스트
- `total`: 총점
- `average`: 평균
- `grade`: 학점

**주요 메서드**:
- `calculateStats()`: 객체 생성 시 총점, 평균, 학점을 자동 계산
- `toString()`: 학생 정보를 보기 좋은 형태로 출력

```java
// 생성자에서 자동으로 통계 계산
public Student(String name, List<Integer> record) {
    this.name = name;
    this.record = record;
    calculateStats();  // 총점, 평균, 학점 자동 계산
}
```

### 📌 StudentInput.java
사용자로부터 학생 정보를 입력받는 **메인 실행 클래스**입니다.

**주요 메서드**:
- `loadCheck()`: 기존 파일이 있으면 데이터 불러오기
- `checkKeyAndInputData()`: 반복문으로 학생 정보 입력받기
- `saveData()`: 입력된 데이터를 파일에 저장

**사용법**:
```
이름: 김철수
국어: 85
영어: 90
수학: 78
과학: 92
=> 저장됨: 김철수 (총점=345, 평균=86.25, 학점=B)

이름: ^^  (종료하려면 ^^ 입력)
입력을 종료합니다.
```

### 📌 StudentOutput.java
저장된 학생 정보를 불러와 **화면에 출력**하는 클래스입니다.

**주요 메서드**:
- `loadObjectFromFile()`: 파일에서 HashMap 형태로 데이터 읽기
- `rearrangeData()`: ArrayList로 변환 후 평균 기준 오름차순 정렬
- `printInfo()`: 정렬된 결과를 순위와 함께 출력

**출력 형태**:
```
[평균 오름차순 성적표]

1) 박민수
   점수: [70, 75, 68, 72]
   총점: 285, 평균: 71.3, 학점: C

2) 김철수
   점수: [85, 90, 78, 92]
   총점: 345, 평균: 86.3, 학점: B
```

### 📌 SortedStudent.java
학생 정보를 정렬하여 **별도 파일로 저장**하는 클래스입니다.

**주요 메서드**:
- `createTreeSet()`: Comparator를 이용해 평균 기준 정렬
- `outputObject()`: 정렬된 데이터를 `orderByAvg.dat` 파일로 저장

**정렬 규칙**:
```java
// 1차: 평균 오름차순
// 2차: 평균이 같으면 이름 사전순
Comparator<Student> avgComparator = 
    Comparator.comparingDouble(Student::getAverage)
              .thenComparing(Student::getName);
```

## 실행 방법

### 1. 학생 정보 입력
```bash
# StudentInput.java 실행
javac StudentInput.java
java StudentInput
```

### 2. 학생 정보 조회
```bash
# StudentOutput.java 실행
javac StudentOutput.java
java StudentOutput
```

### 3. 정렬 결과 저장
```bash
# SortedStudent.java 실행
javac SortedStudent.java
java SortedStudent
```

## 실행 결과 화면

### 학생 성적 정상 입력 및 저장
![학생 성적 정상 입력 화면](Images/InPut.png)

### 학생 성적 오류 입력 화면
![학생 성적 오류 입력 화면](Images/InPutErr.png)

### 저장된 데이터 불러와서 화면 출력
![학생 성적 불러와서 출력](Images/OutPut.png)

### 정렬된 데이터를 파일로 저장
![학생 성적 정렬 파일 저장](Images/Sorted.png)

## 학습 포인트

이 프로젝트를 통해 다음을 배울 수 있습니다:

### 파일 입출력
- `ObjectInputStream`과 `ObjectOutputStream`을 이용한 객체 직렬화
- `FileInputStream`과 `FileOutputStream`을 이용한 파일 읽기/쓰기
- try-with-resources 구문을 통한 안전한 자원 관리

### 컬렉션 프레임워크
- `HashMap`: 학생 이름을 키로 사용한 빠른 데이터 조회
- `ArrayList`: 순서가 있는 데이터 관리 및 정렬
- `TreeSet`: 자동 정렬 기능을 가진 중복 없는 데이터 저장

### 객체 지향 프로그래밍
- 도메인 클래스 설계 (Student)
- 캡슐화: 필드를 private으로 선언하고 getter 사용
- 생성자에서 초기화 로직 처리

### 데이터 정렬
- `Comparator` 인터페이스 활용
- 람다식을 이용한 간결한 정렬 코드 작성
- 다중 조건 정렬 (`thenComparing`)

## 주의사항

- 이 프로그램은 학습 목적으로 제작되었습니다
- `Temp` 폴더가 없으면 파일 저장 시 오류가 발생할 수 있습니다
- 직렬화된 파일은 자바 버전이 달라지면 호환되지 않을 수 있습니다
- 실제 프로젝트에서는 데이터베이스 사용을 권장합니다

## 개선 가능한 부분

- GUI 인터페이스 추가
- 데이터베이스 연동
- 과목 추가/삭제 기능
- 학생 정보 수정/삭제 기능
- 다양한 통계 기능 (최고점, 최저점, 중간값 등)
- 엑셀 파일로 내보내기

## 라이센스

학습 목적의 프로젝트로 자유롭게 사용 가능합니다.
