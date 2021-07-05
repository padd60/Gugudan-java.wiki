# 구구단 
## Gugudan
JVM 안에서 구동 시 console에 2단부터 9단까지 순차적으로 출력한다.

예)
2x1
2x2
 .
 .
 .
9x9


***
> method

```
public class Gugudan {
	public static int[] caculate(int times) {
		int[] result = new int[9];
		for(int i = 0; i < result.length; i++) {
			result[i] = times * (i+1);
		}
		return result;
	}
	
	public static void print(int[] result) {
		for(int i=0; i < result.length; i++) {
			System.out.println(result[i]);
		}
	}
}
```

> main method

```
public class GugudanMain {
	public static void main(String[] args) {
		for(int i=2; i < 10; i++) {
			int[] result = Gugudan.caculate(i);
			Gugudan.print(result);
		}
	}
}
```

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

## Gugudan3
JVM 안에서 구동 시 사용자의 두개의 입력값에 따라 console에 2단부터 첫번째 입력값단까지 1부터 두번째 입력값을 곱한 값을 순차적으로 출력한다.

예) 원하는 구구단은 ? : 이라고 console에 표시되었을 때 8,7을 입력하면..

2x1
2x2
...
2x7
3x1
3x2
...
8x7

> method

```
import java.util.Scanner;

public class Gugudan3Main {
	public static void main(String[] args) {
		System.out.println("원하는 구구단은 ? : ");
		Scanner scanner =new Scanner(System.in);
		String inputValue = scanner.nextLine();
		String[] splitedValue  = inputValue.split(",");
		int first = Integer.parseInt(splitedValue[0]);
		int second = Integer.parseInt(splitedValue[1]);
		
		int[] result = new int[second];
		for(int i=2; i <= first; i++) {
			for(int j=0; j < second; j++) {
				result[j] = i * (j + 1);
				System.out.println(result[j]);
			}
		}
	}
}
```