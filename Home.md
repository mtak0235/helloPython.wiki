# Ongoing Project

## 1일 1알고리즘 파이썬 편

### Policy

***

1. 14일(2주) 중 **10일 이상 commit log**가 있어야 한다. 
   그렇지 않으면 repository의 contributor에서 지워지고 
   slack helloPython에서 계정이 inactive된다.

2. T/O(Table of organization)가 나면 2주 단위로 recruit를 한다. 해당 **recruit는 선착순**이다.

3. contributor에서 지워졌던 사람은 2주 뒤 recruit에 지원할 수 있다.

4. commit message format:
   `[문제 번호] 문제 카테고리 제목, 문제 이름`
   ex. [10171] 입출력과사칙연산, 고양이

5. policy관련 이슈는 **HelloPython Slack 채널**에서 논의한다. (GitHub의 Discussion 사용 안함)

6. Pull Request format:
   `helloPython N기 - intraId`,
   ex. helloPython N기 - mtak

7. branch는 local에서 스스로 만들어 remote 에 push 한다. 
   `git push -u origin intraId`

8. branch name은 본인의 intraId로 한다. 

9. file structure format
   `StepByStep> 문제 카테고리 제목 > intraId > 문제번호.py`

   `CodePlus> 문제 카테고리 제목> intraId> 파일번호.py`

10. 문제 카테고리 제목 규칙

    * empty space는 제거한다.

    * 한글 | 영어 | 숫자 가 아닌 기호는 "_"(언더바:ASCII 95)로 통일한다.

      ex. `401-다이나믹 프로그래밍1(연습)` -> `401_다이나믹프로그래밍1_연습_`

    ![image-20220327172959508](C:\Users\192293\AppData\Roaming\Typora\typora-user-images\image-20220327172959508.png)

    

11. 2주 단위로 일요일에 회의를 진행한다.

    이 때 vacation 여부를 결정하고 policy를 논의한다.

    회의가 끝난 후 PR을 merge한다.

    회의에 불참시 slack helloPython에 알린다.

***
![화면 캡처 2022-03-27 174711](https://user-images.githubusercontent.com/48946398/160273983-6c431c8e-072f-43c9-abe7-d0d60b65c4a3.png)

