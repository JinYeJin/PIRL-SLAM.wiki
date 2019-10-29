# Project DeepSLAM  

# Weekly records(Week1~Week5)    
 
<details>
<summary> Week1 </summary>
<div markdown="1">   

### 1029 화요일 기록  
- 우선 연구보다는 SLAM을 직접 구현해보는 것으로 결정.  
  - 비싼 장비 말고, Monocular 카메라(폰카메라)로 영상 찍어서 그 영상을 기반으로 맵핑시켜보기  
  - 현재 State of the art로 알려진 [ORB SLAM](https://github.com/raulmur/ORB_SLAM2) 사용해보기(준)  
  - [General SLAM Framework & Benchmark GSLAM](https://github.com/zdzhaoyong/GSLAM) 조사 및 사용해보기(민우)  
- **ORB SLAM** 
  - [Github](https://github.com/raulmur/ORB_SLAM2)보고 따라하고 있는데, CMake로 [Pagolin](https://github.com/stevenlovegrove/Pangolin) 빌드 중 여러 문제 발생했지만 잘 해결함  
  - 첫시도 : 51% 에서 막힘(fatal error: Eigen/Core: No such file or directory) -> Eigen 패키지 설치로 해결  
  - 두번째 : 81%(Linking CXX executable VideoViewer) 에서 막힘( ...anaoncda3/envs/slam/lib/libpng16.so.16: undefined reference to 'inflateValidate@ZLIB_1.2.9') ->   
    - [Pangolin/src/CMakeLists.txt 의 160번째 줄](https://github.com/stevenlovegrove/Pangolin/blob/4335035057dc26f98b1a498b9b4843015fc9e5c5/src/CMakeLists.txt#L160) 깃허브 나와있는대로 수정  
    - `$ conda remove libpng` 하고   
`$ sudo apt-get install libpng16-16` 하니까 됨.   
아직도 CMake로 빌드할때 Conda 패키지랑 Global 패키지랑 어떻게 관리해야하는지 확신이 안서고 헷갈림..```  
  - 암튼 빌드 성공  
  
    

</div>
</details>

---  
<details>
<summary> Week2 </summary>
<div markdown="1">   
 
</div>
</details>    

---  

<details>
<summary> Week3 </summary>
<div markdown="1">
 
</div>
</details>    

---  

<details>
<summary> Week4 </summary>
<div markdown="1">

</div>
</details>    

---  

<details>
<summary> Week5 </summary>
<div markdown="1">  
 
</div>
</details>

---  
<details>  
<summary> Collaborators </summary>
<div markdown="1"> 
   
- 김 준    

- 임민우  

- 진예진    

</div>
</details>  
