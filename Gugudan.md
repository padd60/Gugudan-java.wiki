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