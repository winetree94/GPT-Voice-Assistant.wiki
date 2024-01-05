# 첫 단계

**GPT Voice Assistant**를 사용하기 위해서는 런타임인 `python3` 와 패키지 매니저인 `pip` 가 필요합니다.
각 환경의 [설치 지침](https://www.python.org/)에 따라 설치를 완료한 후 아래의 명령어를 사용해 프로젝트를 다운로드하세요.

```bash
git clone https://github.com/winetree94/GPT-Voice-Assistant.git
```

# 의존성 설치

프로젝트는 PC의 오디오 장치를 제어하기 위해서 `PyAudio` 를 사용합니다. 각 운영체제 별로 해당 라이브러리의 [문서](https://pypi.org/project/PyAudio)를 참고하여 필요한 패키지를 설치하세요.

이후 프로젝트의 의존성 설치를 위해 프로젝트 루트에서 아래의 명령어를 실행하세요. 설치 중 오류 발생 시 각 운영체제 별 문서를 확인해주세요.

```bash
python3 -m pip install -r ./requirements.txt
```

# 프로젝트 설정

프로젝트의 `configuration.example.ko.json` 파일 또는 `configuration.example.en.json` 파일을 복사해 `configuration.json` 으로 이름을 변경하세요. 이후 원하는 내용으로 구성하세요. 프로젝트가 실행 될 때 이 설정 파일을 읽게 됩니다. 프로젝트가 동작하기 위해선 최소한 `openai_api_key` 에 OpenAI 의 `AccessKey` 를 지정해야 합니다. 자세한 설정 옵션은 [문서](https://github.com/winetree94/GPT-Voice-Assistant/wiki/Configuration)를 참고하세요.

# 프로젝트 실행

아래의 명령어를 통해 프로젝트를 실행할 수 있습니다. 기본 설정 템플릿을 사용한 경우 운영체제의 기본 지정된 마이크와 스피커가 사용됩니다. 실행 중 오류가 발생한 경우 각 운영체제별 문서를 확인하세요.

```bash
python3 ./src/main.py
```