Welcome to the happyBaby wiki!

하이용.


## BabyDoType
1. FORMULA : 분유
2. BREAST_MILK : 모유
3. POOP : 대변
4. SLEEP : 수면

## 객체 생성 방법

* 분유를 수유하는 경우
    * 섭취량을 ml 단위로 기록
    * BabyDoFactory.getFormula(아기ID, 기준시간, 섭취량, 노트);
* 유축한 모유를 수유하는 경우
    * 섭취량을 ml 단위로 기록
    * BabyDoFactory.getBreastMilk
* 모유를 직접 수유 (직수. Breastfeeding) 할 경우
    * 수유 시간을 기록
    * 아기별로 다 달라서 수유시간을 섭취랑(ml)로 환산하기는 어려움
    * 좌우 밸런싱을 위해 구분하여 기록하나 편의상 구분없이 기록하는 경우 breastfeedingLeft (좌)에 기록.
    * BabyDoFactory.getBreastfeeding()
* 대변은 
    * 양과 색을 기록
    * BabyDoFactory.getPoop()
* 수면시간
    * 시작시간, 종료시간을 기록 
