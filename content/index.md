---
title: 환영합니다.
---
*해당 웹사이트는 **github.io**와 [Quartz](https://quartz.jzhao.xyz)를 기반으로 만들어졌습니다.*
___

## 프로젝트

프로젝트 이름을 누르면 GitHub 저장소로 이동합니다.

<div class="portfolio-projects">

<article class="project_card" data-category="shell,docker,system">
	<h2><a class="project_name" href="https://github.com/hoysong/inception">Inception</a></h2>
	<p class="project_simple_explain"><em>"Docker, Docker Compose를 활용하여 다중 컨테이너 애플리케이션을 만드는 프로젝트"</em></p>
		<ul>
			<li>Nginx, WordPress + PHP-FPM, MariaDB는 각각 하나의 Dockerfile을 가집니다.</li>
			<li>모든 Dockerfile의 베이스 이미지는 Debian Bookworm-slim 버전으로 작성되었습니다.</li>
			<li>Docker Networks를 통해 컨테이너 간 통신을 할 수 있도록 하였습니다.</li>
			<li>Docker Volumes를 사용하여 데이터의 영속성을 보장하였습니다.</li>
		</ul>
</article>

<article class="project_card" data-category="cpp,tcp,git">
	<h2><a class="project_name" href="https://github.com/hoysong/ft_irc">ft_irc</a></h2>
	<p class="project_simple_explain"><em>"RFC 1459/2812를 따르는 소켓 프로그래밍 IRC 서버를 만드는 프로젝트"</em></p>
		<ul>
			<li>서버는 이미 존재하는 irssi 클라이언트 구현체와 호환되어야 합니다.</li>
			<li>inspIRCd, TCPflow, irssi를 통해 테스트 환경을 구성하여 서버/클라이언트 간 응답을 확인하며 구현하였습니다.</li>
			<li>C++로 구현한 첫 프로젝트로 클래스 간 책임 분산을 생각하며 구현하였습니다.</li>
		</ul>
</article>

<article class="project_card" data-category="cpp,qt,tcp,git">
	<h2><a class="project_name" href="https://github.com/hoysong/GUI-Client-for-ft_irc">IRC GUI Client — Qt Widgets</a></h2>
	<p class="project_simple_explain"><em>"Qt Widgets의 UI 구성과 Signal/Slot 기반 이벤트 처리를 학습하기 위해 구현한 IRC GUI 클라이언트"</em></p>
	<img class="project_preview" loading="lazy" src="https://raw.githubusercontent.com/hoysong/GUI-Client-for-ft_irc/main/video.gif" alt="IRC GUI Client 실행 화면" width="640" height="480" />
		<ul>
			<li>Qt Designer를 활용해 서버 접속 정보, 연결 상태, 송신 메시지와 수신 메시지를 확인할 수 있는 GUI를 구성했습니다.</li>
			<li>버튼 클릭, Enter 입력, 서버 연결 및 메시지 수신 등의 동작을 Qt의 Signal/Slot 구조로 연결했습니다.</li>
			<li>QTcpSocket을 사용해 IRC 서버와 비동기 TCP 통신을 구현하고, 연결 성공, 메시지 수신, 소켓 오류 이벤트를 처리했습니다.</li>
			<li>연결 성공 시 PASS, NICK, USER 명령을 자동으로 전송하고, 직접 입력한 IRC 명령에는 CRLF를 추가해 전송합니다.</li>
			<li>화면을 담당하는 MainWindow와 네트워크 통신을 담당하는 IRCGuiControlClient로 책임을 분리했습니다.</li>
		</ul>
</article>

<article class="project_card" data-category="c,graphics,git">
	<h2><a class="project_name" href="https://github.com/hoysong/fdf_fil_de_fer">FdF</a></h2>
	<p class="project_simple_explain"><em>"와이어프레임 풍경을 3D로 표현하는 프로젝트"</em></p>
	<img class="project_preview" loading="lazy" src="https://raw.githubusercontent.com/hoysong/fdf_fil_de_fer/master/video.gif" alt="fdf 실행 화면" width="640" height="480" />
		<ul>
			<li>점의 색상, 좌표, 높이가 명시된 '.fdf' 확장자 파일을 읽어 3D로 시각화합니다.</li>
			<li>각 점을 잇는 선분은 시작점의 색을 시작으로 끝점의 색으로 그라디언트합니다.</li>
		</ul>
</article>

<article class="project_card" data-category="c,graphics,shell,git">
	<h2><a class="project_name" href="https://github.com/hoysong/cub3d">Cub3d</a></h2>
	<p class="project_simple_explain"><em>"울펜슈타인 스타일 레이캐스팅 엔진 구현 프로젝트"</em></p>
	<img class="project_preview" loading="lazy" src="https://raw.githubusercontent.com/hoysong/cub3d/main/video.gif" alt="Cub3d 레이캐스팅 엔진 실행 화면" width="640" height="480" />
		<ul>
			<li>2차원 상의 맵을 3D처럼 보이게 하는 엔진 구현을 목표로 합니다.</li>
			<li>2차원 공간에서 DDA 알고리즘을 활용하여 플레이어와 벽 간의 거리를 구하고, 이를 3D로 렌더링합니다.</li>
			<li>플레이어로부터 멀리 있는 벽부터 그려내는 화가 알고리즘을 사용하여 구현하였습니다.</li>
			<li>맵의 유효성과 메모리 안정성을 검증하기 위해 100개가 넘는 맵 파일을 테스트하는 쉘 스크립트를 작성하였습니다.</li>
		</ul>
</article>

<article class="project_card" data-category="c,git,thread">
	<h2><a class="project_name" href="https://github.com/hoysong/philo">Philosophers</a></h2>
	<p class="project_simple_explain"><em>"스레드, 뮤텍스를 이해하기 위한 dining philosophers problem 프로젝트"</em></p>
		<ul>
			<li>스레드 생성, 뮤텍스 Lock/Unlock 등을 통해 스레드 자원 관리를 학습했습니다.</li>
			<li>임계 영역, 데이터 레이스, 데드락 등의 문제를 직접 체감하며 멀티스레딩을 학습했습니다.</li>
		</ul>
</article>

<article class="project_card" data-category="c,shell,git">
	<h2><a class="project_name" href="https://github.com/hoysong/minishell">Minishell</a></h2>
	<p class="project_simple_explain"><em>"제한된 기능의 Bash 구현 프로젝트"</em></p>
	<img class="project_preview" loading="lazy" src="https://raw.githubusercontent.com/hoysong/minishell/master/video.gif" alt="Minishell 명령어 실행 화면" width="640" height="480" />
		<ul>
			<li>readline()을 통해 받는 사용자 입력을 엄격하게 파싱하여 토큰 단위로 정제했습니다.</li>
			<li>팀원이 토큰을 신뢰할 수 있도록 토큰을 출력하는 디버그 모드를 제공했습니다.</li>
			<li>fork(), wait() 등을 활용해 자식 프로세스를 생성하고, 좀비/고아 프로세스가 발생하지 않도록 관리했습니다.</li>
			<li>pipe()를 활용해 명령어 간 입력과 출력을 연결하는 파이프라인을 구현했습니다.</li>
		</ul>
</article>

<article class="project_card" data-category="c,thread">
	<h2><a class="project_name" href="https://github.com/hoysong/game_of_life">MT Game of Life</a></h2>
	<p class="project_simple_explain"><em>"멀티스레딩 Game of Life를 통해 프레임 속도 변화 측정 프로젝트"</em></p>
	<img class="project_preview" loading="lazy" src="https://raw.githubusercontent.com/hoysong/game_of_life/main/video.gif" alt="멀티스레딩 Game of Life 실행 화면" width="640" height="480" />
		<ul>
			<li>Philosopher의 멀티스레딩 경험과 FdF/Cub3d의 그래픽 경험을 활용한 프로젝트입니다.</li>
			<li>42의 MLX 라이브러리를 통해 "Conway's Game of Life" 규칙을 시각적으로 볼 수 있도록 구현했습니다.</li>
			<li>구현 이후 렌더링 파이프라인 구간별로 멀티스레딩을 적용해 프레임 처리 속도를 측정했습니다.</li>
			<li>120프레임 기준 멀티스레딩 적용 후 55%의 프레임 처리 속도 향상을 확인했습니다.</li>
		</ul>
</article>

<article class="project_card" data-category="shell,system">
	<h2><a class="project_name" href="https://github.com/hoysong/born2beroot">Born2beroot</a></h2>
	<p class="project_simple_explain"><em>"가상머신 내에서 각종 정책들을 준수하는 데비안 환경을 구축하는 프로젝트"</em></p>
		<ul>
			<li>비밀번호, 유저명, 그룹, UFW, SSH 접속 등 여러 정책을 준수하는 환경을 구축했습니다.</li>
			<li>cron 데몬에 스크립트를 사용하여 가상머신의 자원 모니터링을 수행했습니다.</li>
			<li>모든 과정은 CLI로 진행했습니다.</li>
		</ul>
</article>

</div>
