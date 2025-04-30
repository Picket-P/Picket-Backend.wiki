### 요구사항

- **`docker-compose up -d`** 명령어만으로 **Local** 환경에서 바로 **Grafana**를 통한 모니터링이 가능해야 합니다.

### `.yml` vs **`docker-compose configs`**

기존에는 **Tech Spec** 문서에도 그렇고 **yml** 파일을 만들어서 해당 파일의 경로와 **docker container** 내부의 환경 설정 파일 경로를 매핑시켰습니다.

1. **.yml** 파일을 생성하여 **docker container** 경로와 매핑하는 방식
    - 프로젝트 폴더 내부에 해당 파일을 생성해주어야 하는 번거로움이 있었습니다.
    - 파일 생성의 번거로움 까지는 괜찮았으나, 추후에 해당 파일의 경로가 변경되면 그 때 마다 **docker-compose**에서 경로 매핑을 변경해주어야 하는 번거로움이 있습니다.
2. **docker-compose configs** 기능 사용
    - **docker-compose configs** 기능을 사용하여 **content**에 **yml** 파일 내용을 **String** 형태로 작성하고, 해당 **config**의 내용만 **docker container** 내부의 환경 설정 파일과 매핑되도록 구현하였습니다.
    - 때문에, 파일의 경로 변경될 걱정 없이 추후에 환경 설정을 변경하고 싶으면 **content** 내용만 변경해주면 되는 편리함을 보장하였습니다.

### docker-compose configs 기능을 사용하기로 결정했습니다.