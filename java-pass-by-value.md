회사 소모임의 세미나 때 나왔던 잠시 논의되었던 내용이였는데 정리해 보았습니다.

java에 대한 오해를 몇가지 이야기하면서 들었던 주제였는데요, 제가 이 이야기를 꺼낸 이유는 지난주에 어느 게시판에서 다음과 같을 글을 보았기 때문입니다.

http://www.javaservice.net/~java/bbs/read.cgi?m=resource&b=qna2&c=r_p&n=1170400471&p=2&s=t#1170400471[http://www.javaservice.net/~java/bbs/read.cgi?m=resource&b=qna2&c=r_p&n=1170400471&p=2&s=t#1170400471]

아래는 제가 위에 글에 관련 글을 쓰면서 달았던 참고링크입니다.

1.  http://javadude.com/articles/passbyvalue.htm[http://javadude.com/articles/passbyvalue.htm]
2.  http://www.javaworld.com/javaworld/javaqa/2000-05/03-qa-0526-pass.html[http://www.javaworld.com/javaworld/javaqa/2000-05/03-qa-0526-pass.html]
3.  http://blog.naver.com/eureka922?Redirect=Log&logNo=10002121890[http://blog.naver.com/eureka922?Redirect=Log&logNo=10002121890]
요지는 java의 메서드 호출은 무조건 pass by value이다. primitive type은 pass by value, object는 pass by reference라고 말하고 다니는 사람이 있는데, 그건 흔한 오해다.. 이런 내용입니다. Object의 경우도 참조값의 복사가 넘어가므로 primitive와 다를 바가 없다는 거죠.

아래코드의 값을 실행시켜 보시면 아실수 있습니다.

[source,java]
----
public class MyTest3 {
     public static void main(String[] args) {
         StringBuffer sb = new StringBuffer();
         sb.append("3333");

         work(sb);
         System.out.println(sb);

     }
 
     static void work(StringBuffer sb){
 
         sb = new StringBuffer();
 
         sb.append("!11111");
 
     }
 
 }
----

위에서 sb = new StringBuffer() 부분이 있을때와 없을때의 결과를 비교해 보시기 바랍니다.

다음은 첫번째 링크에서 따온 예제를 가지고 한 설명입니다.

자바에서는

> Dog d;
> 
> // 생략..
> 
> d.setName("Fifi");

C or C++'에서는 정확히 다음과 같습니다.

> Dog *d; // C++ // 생략..
> 
> d->setName("Fifi"); // C++ java

자바의 디자이너는 아마도 C와 C++의 포인터와 다르다는 것을 강조하기 위해 pointer라는 말을 감추고 reference라는 용어를 사용하고 있는데, 그것이 더 혼동을 가지고 온 선택이였다는 의견이 있습니다.

Dog d;

를 선언하는 것은 Dog object에 대한 pointer를 선언하는 것이지 Dog object 그 자체를 선언하는 것이 아닙니다. 따라서 d의 값이라는 것은 힙메모리에 있는 객체자체가 아닌 주소값 같은 것, d가 가리키는 힙메모리에 있는 객체와 연결을 위한 값이라고 할 수 있습니다. 그 주소같은 값을 메소드값 호출시에 복사해서 넘기고, 메서드 내에서 그 주소값이 다른 객체를 가리키는 값으로 바뀌었다고 해도 메서드밖으로 전달이 안 됩니다. 그래서 call by value인 것이죠. "참조의 복사본"이 넘어간다는 말이 이런 말입니다. 대신 그 넘어간 주소값을 통해서 그것이 가리키는 객체의 멤버변수나 배열의 요소에 대해서는 변경을 할 수 있겠죠.

pass by reference와 pass by value의 정의에 대해서는 다음의 링크를 참고하시기 바랍니다.

http://www.javaservice.net/~java/bbs/read.cgi?m=resource&b=qna2&c=r_p&n=1056462901&k=Parameter%20passing%20methods&d=t#1056462901[http://www.javaservice.net/~java/bbs/read.cgi?m=resource&b=qna2&c=r_p&n=1056462901&k=Parameter%20passing%20methods&d=t#1056462901]

java의 reference 타입이 매개변수로 넘어갔으니 pass by reference라고 연상되기 쉬운, 용어상의 혼란도 이 오해의 한 원인인것 같습니다.

제일 위에 건 2번 링크를 보면 쓰인 시점이 2000년도인데 그때도 이미 "I'm really tired of hearing folks (incorrectly) state "primitives are passed by value, objects are passed by reference. - 그런 말 듣는데 지쳤다." 라는 쓰고 있습니다. 첫번째 링크는 오죽했으면 제목 뒤에 'damm it!'이 붙어있습니다.

사실 저도 java를 처음 배운건 1999년이였는데 2004년정도가 되어서야 이 사실을 알게 된것 같습니다 ^^; 아마도 java를 쓰는 동안은 계속 반복될 질문과 답변이 아닐까하는 생각도 드네요.

'''

이에 대한 언급한 다른 자료들

Java Language Spec

http://java.sun.com/docs/books/jls/second_edition/html/classes.doc.html#37472[http://java.sun.com/docs/books/jls/second_edition/html/classes.doc.html#37472]

http://www.javaranch.com/campfire/StoryCups.jsp[http://www.javaranch.com/campfire/StoryCups.jsp]   
http://www.javaranch.com/campfire/StoryPassBy.jsp[http://www.javaranch.com/campfire/StoryPassBy.jsp]Head first java 4장, 객체의 행동(번역판 111페이지)

Refactoring, 번역판 161페이지. "Java는 엄격하게, 모든 경우에 값에 의한 전달을 사용한다"

전문가가 들려주는 java이야기 58쪽

----

https://www.facebook.com/tobyilee/posts/10222585502760852

----



```java
public class ReferenceTest {
	public static void main(String[] args) {
		String x1 = "Hello";
		String y1 = "World";
		swap(x1, y1);
		System.out.println(x1);

		int x2 = 1;
		int y2 = 2;
		swap(x2, y2);
		System.out.println(x2);

	}

	static void swap(Object x, Object y) {
		Object temp = x;
		x = y;
		y = temp;
	}
}
```

-"World"가 나온다고 말하면 틀린 대답입니다.
- x1,y2가 안 바뀌어서 "Hello"가 나온다고 대답하면 그렇다면 왜 Java에서 객체타입은 call by reference로 전달된다고 생각하는지 물어볼 수 있습니다.

제임스 고슬링의 언급을 참고하여  정리하자면 Java 메서드 호출은  'Call by value'로, '객체에 대한 레퍼런스 값'이 전달된다 더 정확한 대답입니다.



JavaScript는 모두 call by value라고 하는 주장도 있군요.

https://spoit.tistory.com/30

C, Java등에서도 비슷한 논쟁이 꽤 많습니다.

그런데, 권위있는 JavaScript definite Guide를 기준으로한다면 JavaScript는 call by reference로 설명해도 무난해 보입니다.

https://docstore.mik.ua/orelly/webprog/jscript/ch11_02.htm

개인적으로는 JavaScript도 call by sharing이라는 개념으로 설명하는게 더 명확하지않나 싶습니다.

- http://milooy.github.io/TIL/JavaScript/call-by-sharing.html#%E1%84%80%E1%85%A7%E1%86%AF%E1%84%85%E1%85%A9%E1%86%AB
- https://velog.io/@aiden/call-by-value-vs-call-by-reference-feat.-call-by-sharing




Java는 Call by Value만 있다고 저는 생각하고 제임스 고슬링도 그렇게 책에서 언급한적이 있었다고합니다.

최근  이일민님의 포스팅에서 관련된 내용을 봐서 여기에도 옮겨봅니다.

https://www.facebook.com/tobyilee/posts/10222585502760852

> 96년에 자바를 처음 공부할 때 자바에는 call(pass) by value 만 있다고 배웠고, 그런줄 알고 그 뒤로 한번도 관련된 생각을 해본적이 없었다. 근데 최근에 몇몇 분들로부터 자바 개발자 기술 면접 때 자바의 call by value, call by reference의 차이점에 관한 질문을 받았다는 얘기를 들었다. 무슨 이런 하나마나한 질문을 왜 하는 거지라고 생각했는데, 이어지는 이야기가 자바에는 call by value만 있다고 답변을 하니, 그렇지 않은데,라는 면접관의 피드백이 이어졌다고. 그렇게 답을 한 사람 중 기술면접에서 탈락한 사람도 있고. 딱 그 질문에 대한 답변 때문인지는 알 수 없으나.
> 아무튼 호기심이 생겨서 검색을 해봤다. 충격적이게도 최근까지도 자바에 call by reference가 있느냐, call by value와 어떻게 다르냐 등의 이야기가 각종 아티클과 자바 서적에 나와 있고. 관련된 논쟁이 여기저기서 진행중이더라.
> 왜 자바에 call by reference가 있다는 이야기를 하는 걸까 궁금해졌다.
> 일단 결론은 내가 알고 있는 것과 다르지 않다. 자바는 by reference로 함수를 호출하거나 파라미터를 전달하지 않는다. 자바를 만든 제임스 고슬링이 쓴 이 책에서 명확하게 지적한다.
> "Some people will say incorrectly that objects are passed “by reference.” In programming language design, the term pass by reference properly means that when an argument is passed to a function, the invoked function gets a reference to the original value, not a copy of its value. If the function modifies its parameter, the value in the calling code will be changed because the argument and parameter use the same slot in memory.
> ...
> The Java programming language does not pass objects by reference; it passes object references by value."
> - The Java Programming (David Holmes, Ken Arnold, James Gosling)
> 그렇다면 왜 자바에서 call by value와 call by reference 이야기를 하는 사람들이 있을까?
내 생각엔, 이건 "reference"라는 자바의 용어를 "by reference"라는 프로그래밍 언어의 컨셉과 혼동해서 생기는 문제인 듯한다.
> "The reference values (often just references) are pointers to these objects.."
> - Java Langauge Specification 
> 자바의 "reference"는 "reference value"를 줄인 말이다. 레퍼런스 값(value)이라고. 그러니 레퍼런스는 값과 어떻게 다른가라는 질문을 할 수 있겠나. 
> 언어 스펙의 설명처럼 레퍼런스는 다른 말로 하면 포인터이다. 포인터 값을 파라미터로 넘겨서 포인터가 가리키는 대상의 상태를 호출 받은 함수에서 변경할 수 있으니 C에도 call by reference가 있다는 식의 이야기와 비슷하다. 
원시(primitive) 타입과 참조(reference) 타입을 전달할 때 생기는 차이점을 설명하기 위해서 굳이 call by value, call by reference라는 어디서 많이 들어본 용어를 가져다 쓴 듯하다.
어쨌든, 나는 call by reference라는 용어를 가지고, 그걸로 레퍼런스(값)이라는 개념을 알고 있는지 확인하려는 기술면접 질문은 정말 아니다싶다.
혹시라도 그런 질문을 받는다면 의도를 파악하고, 적절하게 풀어서 답을 하긴 해야지. 자바에는 call by value 방식만 있는데, 레퍼런스 값을 call by value로 전달하면 호출된 메소드 내에서 호출 한 쪽에서 참조하고 있던 오브젝트 내부 값을 변경할 수 있다, 정도. 
> 영어로 답변한다면, 오라클의 자바 튜토리얼 Passing Information to a Method or a Constructor 항목에 나오는 다음 내용이면 딱이겠다.
> "Reference data type parameters, such as objects, are also passed into methods by value. This means that when the method returns, the passed-in reference still references the same object as before. However, the values of the object's fields can be changed in the method, if they have the proper access level."
> - ORACLE The Java™ Tutorials
> call by reference가 오래 전에는 call by name이라고도 했다고 하는데, 포트란 알골 시절에. 
Rust를 해보면 새로운 개념의 인자 전달 방식이 등장하는데. 아 머리야.


윗댓글에 이어서 보충하면,  'Java는 primitive type 변수는 call by value로 동작하고 객체를 가리키는 변수는 call by reference로 동작한다'는 정답은 아니라고 저는 생각합니다. 어떻게 동작하는지 알고 있는 가능성은 높으니 부분 점수 정도는 줄만합니다.

그렇게 대답할 경우 아래의 경우를 추가 질문할수 있습니다. (채팅창으로 간단히 코드를 입력할수 있겠습니다.)

--------
아래와 같이 메서드를  호출할 경우 화면에는 어떤 값이 출력될까요?

```java
public class ReferenceTest {
	public static void main(String[] args) {
		String x1 = "Hello";
		String y1 = "Naver";
		swap(x1, y1);
		System.out.println(x1);

		int x2 = 1;
		int y2 = 2;
		swap(x2, y2);
		System.out.println(x2);

	}

	static void swap(Object x, Object y) {
		Object temp = x;
		x = y;
		y = temp;
	}
}
```
--------

위에서 "Naver"가 나온다고 말하면 틀린 대답입니다.
x1,y2가 안 바뀌어서 "Hello"가 나온다고 대답하면 그렇다면 왜 Java에서 객체타입은 call by reference로 전달된다고 생각하는지 물어볼 수 있습니다.

바로 윗 댓글에서 언급된 제임스 고슬링의 언급을 참고하여  정리하자면 Java 메서드 호출은  'Call by value'로, '객체에 대한 레퍼런스 값'이 전달된다 더 정확한 대답입니다.

Java에서 객체 레퍼런스에 대한 설명은 '헤드 퍼스트 자바'에서는 다음과 같이 되어 있습니다.
참고할만해서 가져와봅니다.


<img width="1017" height="1166" alt="image" src="https://github.com/user-attachments/assets/c756e454-1ba1-465b-99b8-c8549b88bd21" />
