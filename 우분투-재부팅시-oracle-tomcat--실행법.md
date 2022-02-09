# EC2 재부팅시 lsnrctl 실행관련
꼭 ubuntu 계정으로 실행하자 loot나 oracle 로는 명령어가 안먹음..   
이거만 4시간했음 그리고 왠만하면 서버를 재부팅 하지 말자 자동실행 등록해두자   
나는 오라클을 한번 삭제한후 다시 설치해서  vi /etc/oratab에 두개가 떠서 지금은 자동실행 불가능 할것으로 보임   
다음에 다시 서버를 구축할일이 생기면 톰캣과 db쪽에 자동실행을 걸어두는게 제일 좋은방법임   
# tomcat
**root** 계정으로 /usr/local/apach-tomcat9.0.56/bin# 경로에서 ./startup.sh를 사용해서 실행함   

# oracle
**ubuntu** 계정으로 oracle은 sqlplus '/as sysdba'로 접속후 startup 을해주고 다시 리눅스로 돌아와서 리스너도 켜줘야함 lsnrctl start



