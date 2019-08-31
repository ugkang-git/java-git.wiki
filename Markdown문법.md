# Markdown문법
### markdown을 활용해 문서를 작성한다.
### 학습하는 내용을 정리하는 습관을 만들자.

`package sec01.exam11;

import java.io.IOException;

public class KeyboardToStringExample {
	public static void main(String[] args)  throws IOException{
		//키보드로부터 읽은 바이트를 저장하기 위한 배열 생성 
		byte[] bytes = new byte[100];
		
		System.out.print("입력:");
		int readByteNo = System.in.read(bytes);
		
		//bytes 배열에 저장한 문자코드를 문자열 객체로 저장(리턴값제외)
		String str = new String(bytes, 0, (readByteNo - 2));
		System.out.println(str);
	}
}
`