# Project DeepSLAM  

# Weekly records

<details>
<summary> Week1 </summary>
<div markdown="1">   

### 1030 수요일 기록  
- 우선 연구보다는 SLAM을 직접 구현해보는 것으로 결정.  
  - 비싼 장비 말고, Monocular 카메라(폰카메라)로 영상 찍어서 그 영상을 기반으로 맵핑시켜보기  
  - 현재 State of the art로 알려진 [ORB SLAM](https://github.com/raulmur/ORB_SLAM2) 사용해보기(준)  
  - [General SLAM Framework & Benchmark GSLAM](https://github.com/zdzhaoyong/GSLAM) 조사 및 사용해보기(민우)  
- **ORB SLAM** 
  - 우선 [Dataset](http://www.cvlibs.net/datasets/kitti/eval_odometry.php) 받아서 그 영상으로 돌려볼 예정. 65기가짜리 Color 영상 다운받음.  
  - [Github](https://github.com/raulmur/ORB_SLAM2)보고 따라하고 있는데, CMake로 [Pagolin](https://github.com/stevenlovegrove/Pangolin) 빌드 중 여러 문제 발생했지만 잘 해결함  
  - 첫시도 : 51% 에서 막힘(fatal error: Eigen/Core: No such file or directory) -> Eigen 패키지 설치로 해결  
  - 두번째 : 81%(Linking CXX executable VideoViewer) 에서 막힘( ...anaoncda3/envs/slam/lib/libpng16.so.16: undefined reference to 'inflateValidate@ZLIB_1.2.9') ->   
    - [Pangolin/src/CMakeLists.txt 의 160번째 줄](https://github.com/stevenlovegrove/Pangolin/blob/4335035057dc26f98b1a498b9b4843015fc9e5c5/src/CMakeLists.txt#L160) 깃허브 나와있는대로 수정  
    - `$ conda remove libpng` 하고   
`$ sudo apt-get install libpng16-16` 하니까 됨.   
아직도 CMake로 빌드할때 Conda 패키지랑 Global 패키지랑 어떻게 관리해야하는지 확신이 안서고 헷갈림..```  
  - 암튼 Pangolin 빌드 성공  
  - ORB SLAM 빌드하려고 했는데, 처음부터 다시 해야함. conda python 3.7로 했는데, opencv 3.2는 python 3.7에서 안됨. 개빡침
  - error: usleep is not declared in this scope => [Link](https://github.com/raulmur/ORB_SLAM2/issues/337) As a result, you should add `#include <unistd.h>` in `ORB_SLAM/include/System.h`file.


### 1030 수요일 기록2 
- 데이터셋 다운로드
  - [KITTI](http://www.cvlibs.net/datasets/kitti/index.php) 데이터셋 다운로드
    - [paper](http://ww.cvlibs.net/publications/Geiger2013IJRR.pdf)
    - raw, odometry, depth 데이터셋 다운로드
  - [NYU_DEPTH_V2](https://cs.nyu.edu/~silberman/datasets/nyu_depth_v2.html) 데이터셋 다운로드
    - [paper](https://cs.nyu.edu/~silberman/papers/indoor_seg_support.pdf)
  - [mono-dataset](https://vision.in.tum.de/data/datasets/mono-dataset)
  - [MEGADEPTH](http://www.cs.cornell.edu/projects/megadepth/) 데이터셋 다운로드
    - [paper](https://arxiv.org/pdf/1804.00607.pdf)
- [COLMAP](https://colmap.github.io/) 설치 마무리
  - [paper](https://demuc.de/papers/schoenberger2016sfm.pdf)
  - cmake시, PATH 관련 오류로(/home/(user)/anaconda3/lib) COLMAP 실행 시 오류
  - ccmake로 폴더 PATH usr/lib/x86_64-linux-gnu/로 조정 후 설치 시 정상 작동
- [GSLAM](https://github.com/zdzhaoyong/GSLAM) 설치
  - [paper](https://arxiv.org/pdf/1902.07995.pdf)
  - 정상 설치 후 테스트 완료, 추가로 KITTI 데이터셋을 이용하여 테스트 수행 예정

### 1031 목요일 기록  
  - ORB SLAM 세팅 완료 및 Example 수행(KITTI, TUM Dataset 테스트 해본 결과 잘 됨)
  - KITTI는 Monocular Data라서 따로 전처리 할 게 없었는데, TUM은 RGB-D Data라서 전처리 코드로 뭔가 추가 데이터를 만들어야 했음.
(associate.py로 association.txt 파일 생성 해야 됨)  

### Todo  
  - ORB SLAM Paper 읽어보고 원리 및 내용 파악  
  - calib.txt, time.txt 같은 데이터 이해  
  - 짐벌 오면 받아서 정통연 촬영해보고 돌려보기  
  - 김동주박사님 Comment : 근데 짐벌로 돌려서 하면 너무 영상퀄리티가 좋은데 일반사용자들은 짐벌없이 촬영할건데, 그 두개 비교했으면 좋겠다. 


</div>
</details>


<details>
<summary> Week2 </summary>
<div markdown="1">   

#### 1105 화요일    
  - 짐벌 도착  
  - **Todo**  
    - ORB SLAM Paper 읽어보고 원리 및 내용 파악  
    - calib.txt, time.txt 같은 데이터 이해  
    - 짐벌로 영상 촬영 후 ORB SLAM 돌려봐야함  

#### 1106 수요일  
  - 정의한 연구원님에게 정보통신연구소 평면도 자료 받음. 나중에 결과물 비교할 때 쓰면 좋을 듯?  
  - **Todo**  
    - [ORB SLAM (2말고 1) Github](https://github.com/raulmur/ORB_SLAM)보면서 환경세팅하기  
    - 논문이랑 깃헙보면서 calib.txt, time.txt 같은 데이터 이해  
    - [SLAM KR Online Study](https://www.youtube.com/playlist?list=PLubUquiqNQdOTNocmWCSWk9ZaWhV7ubCD) 자료 공부  
      - SLAM 배경지식이 딸려서 논문이 잘 안읽힘...  
    - CNN, RNN 같은 딥러닝 적용한 SLAM 논문도 몇개 찾아 놓긴 했음(위 SLAM KR 유투브에 오프라인 세미나 영상에 잘 소개해줌). 대부분 기존 SLAM에 성능 개선 목적으로 딥러닝 추가 한것으로 보이는데, 우선 기존 SLAM을 좀 이해해야 이런 논문도 읽히기 때문에 기존 SLAM에 대한 이해가 우선  

#### 1107 목요일  
  - 내일(금요일) 김동주 박사님 출장으로 발표 다음주 월(11월 11일)로 미뤄짐   

#### 1108 금요일
  - ORB Feature 개념 이해 후 ORB SLAM 및 기타 Monocular SLAM 비교를 위한 GSLAM 작동 시도 --> 실패
  - 각종 컴파일 수정 후 실행 --> 안됨
  - 방향을 변경해서 ORB SLAM만 작동시켜서 연구실 모형 작동 시도
    - Calibration 수행을 위한 [Camera calibration](https://darkpgmr.tistory.com/32) 개념 공부
    - Calibration 후 데이터셋이 아닌 동영상 파일을 어떻게 실행시기는 지 설명되어있는 홈페이지 따라서 실행 [python 코드 및 과정 홈페이지](https://medium.com/@j.zijlmans/orb-slam-2052515bd84c)
    - 연구실 동영상 촬영 후, 프레임 별 이미지 및 타임스탬프 생성
      - 실시간 동영상 촬영이 아니라 코너 생성을 위해 충분한 촬영 시간을 측정하기가 어려움 --> ROS를 이용한 실시간 촬영 고려
    - SLAM 데이터 생성
      - Corner를 자주 놓치는 현상 발생, ORB Slam 실행 알고리즘 분석 필요
  - ORB Slam을 기반으로 딥러닝 적용할 방안 연구
</div>
</details>

<details>
<summary> Week3 </summary>
<div markdown="1">

#### 1114 목요일
- 정보통신연구소 2층 전체 map 구성해봄

#### 1115 금요일
- SLAM에 딥러닝 적용 방안 생각
- 생각한 것과 같은 내용의 논문 ICCV 2019에 올라와 있음, [SLAMANTIC](http://openaccess.thecvf.com/content_ICCVW_2019/papers/DL4VSLAM/Schorghuber_SLAMANTIC_-_Leveraging_Semantics_to_Improve_VSLAM_in_Dynamic_Environments_ICCVW_2019_paper.pdf)

</div>
</details>


<details>  
<summary> Collaborators </summary>
<div markdown="1"> 
   
- 임민우  

- 진예진    

</div>
</details>  

- 김 준    
