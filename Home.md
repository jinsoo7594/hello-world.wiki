#제목
여기는 본문

* 리스트 1
* 리스트 2

> 여기는 인용문

```
public int[] solution(int money) {
		
		int[] result = new int[9]; // set result number to return
		int[] filter = new int[] {50000, 10000, 5000, 1000, 500, 100, 50, 10, 1};
		for(int i=0; i<9; i++) {
			if(money>filter[i]) {
				result[i] = money/filter[i];
				money = money%filter[i];
			}
		}
		

		return result;
	}

```