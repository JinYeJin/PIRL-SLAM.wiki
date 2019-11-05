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

### 1105 화요일 기록  
  - 짐벌 도착  
  #### Todo  
    - ORB SLAM Paper 읽어보고 원리 및 내용 파악  
    - calib.txt, time.txt 같은 데이터 이해  
    - 짐벌로 영상 촬영 후 ORB SLAM 돌려봐야함  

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
