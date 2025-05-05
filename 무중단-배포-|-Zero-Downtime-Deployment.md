개요
> 무중단 배포를 구현한다.

환경
> - 스프링부트 웹서버 : kali linux (home)<br>
>     - device : lg gram(2014)
>     - cpu : intel pentium 3558u
>     - ram : DDR3L 8 GB * 1
>     - storage : M.2 SSD 128 GB
> - CI/CD tool : jenkins

Jenkins
> `# sudo apt update`<br>
> `# sudo install openjdk-17-jdk git nginx`<br>
> `# wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -`<br>
> `# sudo sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'`<br>
> `# sudo apt update`<br>
> `# sudo apt install jenkins`<br>
> `# sudo systemctl enable jenkins`<br>
> `# sudo systemctl start jenkins`<br><br>
> 여기서 jenkins는 8080포트로 실행되었기 때문에 8080포트를 포트포워딩 하여 외부에서 접속 가능하도록 설정한다.<br>



Kali Linux
> 구형 펜티엄 노트북을 사용했기 때문인지 Kali linux 설치부터 패키지 설치 과정이 매끄럽지 못하다.<br>
> `apt install (package)`<br>
> 명령어 실행시 대부분의 패키지가 정상적으로 설치되지 않았기 때문에 다음의 명령어로 설치를 완료하여야 했다.<br>
> `apt install --fix-missing (package)`<br>
> 