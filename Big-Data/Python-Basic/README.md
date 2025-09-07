# How to install Anaconda in Windows 11

[Anaconda Installation Website](https://www.anaconda.com/download)

1. 위 사이트에서 필요한 아나콘다를 설치한다. (제 기준 아나콘다를 설치)

[Starting conda](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html)

2. 설치가 끝나면 위 내용으로 아나콘다 사용법을 설명해준다.

3. 아나콘다는 파일, 패키지, 패키지 의존성을 각 컨테이너로 환경을 분리해서 작업을 할 수 있도록 해주는데, 그 방법은 아래와 같다.

```bash
conda create -n <env-name>
```

환경 생성 시, 패키지까지 추가하고 싶다면 아래와 같이 진행하면 된다.
```bash
conda create -n myenvironment python numpy pandas
```

특정 경로에 환경 직접 생성
```bash
conda create -p D:\Anaconda3_envs\myenv python=3.11
```

어떤 환경들이 있는지 확인하기 위한 명령어. 현재 적용되어 있는 환경에는 (*) 표기가 되어 있다.

4. 환경 목록 확인
```bash
conda info --envs
```

5. 패키지 설치
```bash
# via environment activation
conda activate myenvironment
conda install matplotlib

# via command line option
conda install --name myenvironment matplotlib
```

<details>
<summary>환경 위치 변경</summary>
기존 환경 활성화<br>
conda activate oldenv<br><br>

환경 내보내기<br>
conda env export > oldenv.yml<br>

환경 비활성화<br>
conda deactivate<br>

새 위치에 환경 생성<br>
conda env create -p D:\Anaconda3_envs\oldenv -f oldenv.yml

셸에 따른 초기화
conda init powershell
conda init cmd.exe
conda init bash
</details>




