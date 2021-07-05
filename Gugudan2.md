## Gugudan2
JVM 안에서 구동 시 사용자의 입력값에 따라 console에 2단부터 입력단까지 1부터 입력값을 곱한 값을 순차적으로 출력한다.

예) 원하는 구구단은 ? : 이라고 console에 표시되었을 때 8을 입력하면..

2x1
2x2
...
2x8
3x1
3x2
...
8x8

***

>main method

```
import java.util.Scanner;

public class Gugudan2Main {
	public static void main(String[] args) {
		System.out.println("원하는 구구단은 ? : ");
		Scanner scanner =new Scanner(System.in);
		int number = scanner.nextInt();		
		int[] result = new int[number];
		for(int i = 2; i <= number; i++) {
			for(int j = 0; j < result.length; j++) {
				result[j] = i * (j+1);
				System.out.println(result[j]);
			}
		}
	}
}
```
