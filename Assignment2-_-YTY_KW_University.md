Welcome to the Assignment2 wiki!

이 프로그램은 6개의 큰 함수로 이루어져 있습니다.

1. 파일 정보 받아 오기 - filestat
2. 파일 시간 받아 오기 - filetime
3. 파일 사이즈 비교하기 - sizecmp
4. 파일 블락 수 비교하기 - blockcmp
5. 파일 수정 날짜(월/일) 비교하기 - datecmp
6. 파일 수정 시간(시/분) 비교하기 - timecmp

1,2 번 함수는 정보와, 시간을 가져 올 뿐 아무런 출력을 하지 않습니다.

3,4,5,6번 함수는 비교를 하는 함수입니다. 따라서 각 비교 값에 대한 출력값이 존재합니다.


이 프로그램은 두 개의 파일을 대상으로 진행됩니다.

두 파일명은 text1 text2가 되어야 합니다. 확장자가 반드시 없어야 한다는 것에 주의하십시오.


위 프로그램은 ubuntu 환경에서 개발 되었으며,

언어는 C언어로 작성하였고 g++로 컴파일 하였습니다.


#include <stdio.h>

#include <sys/types.h>

#include <sys/stat.h>

#include <unistd.h>

#include <time.h>

위 5개의 헤더를 반드시 선언해야 합니다.


구조체는 stat, tm 두 개를 사용했습니다.


추가 기능을 위 구조체를 찾아서 변형시켜 이용하십시오.


만일 오류를 발견하였다면 issue 부탁 드립니다.



