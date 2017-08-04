## The mathematical formulas used in the application

### 1. Inclination

- Null
      
      /**
      * 기울기를 반환한다.
      * @param prevX : 현재 X 값에서 -10을 한 값.
      * @param prevY : 이전 에너지 값.
      * @param currX : 이전 X 값에서 +10을 한 값.
      * @param currY : 현재 에너지 값.
      * @return 기울기.
      */
      private int getInclination(int prevX, int prevY, int currX, int currY) {
         int inclination;

         if((currX - prevX) != 0){ // ArithmeticException : divide by zero.
             inclination = (int)(((float)(currY - prevY)/(float)(currX - prevX))*10);
         }else{
             inclination = 0;
         }

         return inclination;
      }

***
### 2. Standard Deviation
- Null

      /**
       * 표준 편차 값을 반환한다.
       * @param list 진폭 값을 가지는 리스트.
       * @param average 진폭 평균 값.
       * @return (int type) 진폭의 표준 편차.
       */
       public int getStandardDeviation(final List<Integer> list, final int average){
          float standardDeviation = 0;

          for(int i=0; i<list.size(); i++){
              standardDeviation += (list.get(i) - average) * (list.get(i) - average);
          }
          if(list.size() != 0){
              standardDeviation = standardDeviation / (list.size() - 1);
          }

          standardDeviation = (float) Math.sqrt((double)standardDeviation);
          standardDeviation = (float) Math.sqrt((double)standardDeviation);

          return (int)standardDeviation;
      }

