# 02 20 

This is a normal paragraph:

 from django.db import models

class Fcuser(models.Modl):
	username = models.CharField(max_length=64,
				  verbose_name='사용자명')
	password = models.CharField(max_length=64,
				  verbose_name='비밀번호')
	registered_dttm = models.DateTimeField(auto_now_add=True,
				  	    verbose_name='등록시간')

	class Meta:
	    db_table = 'fastcampus_fcuser'

python manage.py runserver - 서버동작

python manage.py creatsuperuser - 수퍼 유저 등록

python manage.py makemigration - Models 의 내용을 저장 및 수정

python manage.py migration - Models 의 데이터를 db에 저장

class Meta:
	    db_table = 'fastcampus_fcuser' 

end code block

class Meta:
	    db_table = 'fastcampus_fcuser' 부분은 데이터베이스의 테이블 명을 지정하는 부분이다.

This is normal paragraph:

 class FcuserAdmin(admin.ModelsAdmin):
    list_display = ('username', 'password')

admin.site.register(Fcuser, FcuserAdmin)

end code block

admin.py 에대한 영역이며, 이부분은 클래스 객체가 리스트업되는게아니라
이 명령어는 모델들의 필드들이 리스트 업 이된다.

## 01 

프레임워크 - 라이브러리와 차이는 프레임워크는 기본 골조라면,
라이브러리는 기타 자재등이 될수있다,  자주쓰는 코드의 집합체.

### 02

 모델 - 데이터의 정의 와 데이터관련 파트

    뷰 - 사용자의 요청과 응답에대한 로직 파트
	주소 / 함수
       이기능은 다른 파일에있는 함수를 쉽게 가져다 쓸수있게
        해주는 역할다. (url 패턴 부분)
    템플릿 - html이라고 생각하자. 화면 설계 파트
    request 는 사용자 인자값을 받는다

#### 03

 프로젝트 구성

코드 단어 : virtualenv - 가상환경 설정을 위해 필요한 패키지
	 가상환경 파일 _venv  virtualenv 의줄임말
	  
	   django-admin startproject 프로젝트이름 - 프로젝트 시작시사용
    	  
	   django-admin startapp 앱이름 - 앱만들때마다 사용

프로젝트 - 하나의 웹사이트를 개발할때 프로젝트를 짠다고 표현한다.

앱 - 웹 사이트를 전반적으로 구성하는것들, 즉
      프로젝트안의 하나하나의 기능 들을 앱이라고 일컫는다.
      예를 들어서 게시판이나 목록같은것들도 하나의 앱이다. 

##### 04 

템플릿은 기본적으로 어디에다 만들든 위치는 상관없지만, 강의에서는
    앱 내부에서 템플릿 파일을 생성했다.

    모델에서는 데이터를 정의하는것이기 때문에 class같은 범위가 큰 문법을
    사용한다.

    뷰 에서는 모델보다 비교적 범위가 작은 def같은 문법을 사용한다.

이로써 하나의 앱하나당 모델, 뷰, 템플릿이 다 들어갔다.


class와 self 의 이해. 

클래스변수 = 전역변수 = 글로벌 변수

인스턴스 변수 = 지역변수 = 로컬변수

네임스페이스 = 특정 객체의 위치를 가리키는 뜻


05 프로젝트 내의 앱을 적용시키기위해 settings 파일에 insatall 항목에
    앱을 추가시킨다. "앱 이름",

마크다운 코드 삽입 명령어

this is a normal paragraph:

 this is a code block.

end is a code block


