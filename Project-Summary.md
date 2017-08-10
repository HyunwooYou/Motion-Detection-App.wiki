![](https://cafeptthumb-phinf.pstatic.net/MjAxNzA4MDJfMTc5/MDAxNTAxNjQzNjAxNTU0.2hMu67-8rY_Wlw1vk0sj2xcWzZSltm_P6qG5dYi7luEg.pGa9Nvdp4o9XVND1Mis3jzGlv9D0bS5iCB8uD_3YeVIg.JPEG.gusdn1460/K-001.jpg?type=w740)
사용자가 휴대폰을 호주머니에 넣은 상태로 움직일 때 움직임별로 x,y,z 가속도 값이 다르게 측정되는 것을 보여주는 그래프입니다. 사용자 동작별로 서로 다른 그래프 패턴이 존재하는 특징이 있습니다. 휴식, 걷기를 비교했을 때 그래프의 진폭 값이 다름을 파악했습니다. x,y,z 가속도 센서 값들로 구성된 그래프 분석에 주안점을 두고 동작을 분류했습니다. 휴식, 걷기, 달리기, 계단 오르내리기, 자전거 동작을 감지했습니다. 
<br><br><br><br>

![](https://cafeptthumb-phinf.pstatic.net/MjAxNzA4MDJfMjM5/MDAxNTAxNjQzNjAxNzcw.HMcwbx-41xHjlicFqzEZzWWPLzI99hIs1Rg-73gHZOsg.iuumV7MD7QG8eZ6u2jekT-u3oV3rOgT1EfPV8gd7NGcg.JPEG.gusdn1460/K-002.jpg?type=w740)
<br><br><br><br>

![](https://cafeptthumb-phinf.pstatic.net/MjAxNzA4MDJfNzcg/MDAxNTAxNjQ5NDg1Njk1.iF9tMYqG7MvrJuIxylGZ8x9vEgwJEd_jY-e_wIlaJ5og.Sbe0jf76pbgtRMvzid4AsgxiZJu91bBvoYSwklEEFCsg.JPEG.gusdn1460/K-010.jpg?type=w740)
휴식, 걷기, 달리기를 구분하기 위해 x,y,z 가속도 센서 값을 에너지 값으로 환산하고 Heuristic 방식을 통해 임계치를 설정했습니다. 가공된 데이터로 이루어진 진폭 값들의 평균을 기준으로 휴식은 0 ~ 300, 걷기는 300 ~ 600, 달리기는 680 ~ 1300 정도의 범위로 데이터가 군집했습니다. 세가지 기본 동작은 에너지 값으로 분류하였고 자전거와 계단 오르내리기는 x,y,z 가속도 센서 값들의 변화를 세분화하여 비교했습니다. 
<br><br><br><br>

![](https://cafeptthumb-phinf.pstatic.net/MjAxNzA4MDJfMjA0/MDAxNTAxNjQzNjAyMzgz.H1e3qdF8_9X__BDkaCatmmzjKwYEpkqov5wB-flNyYAg.TExEyosblUHIY8W_SNNYhC8tS5CnfSjO5OAN06_G-vEg.JPEG.gusdn1460/K-005.jpg?type=w740)
<br><br><br><br>

![](https://cafeptthumb-phinf.pstatic.net/MjAxNzA4MDJfMTAx/MDAxNTAxNjUxMTE5MDA3.5soAJo56XzxtKZqFGgXwZRj293oRRZggLTOmWw4TU1Eg.-XGw1ALQtHhVHBaXQztyNIFtSfozQ-H7ggglD1jhIKsg.JPEG.gusdn1460/K-001.jpg?type=w740)
걷기와 계단 오르내리기의 에너지 값이 비슷함을 파악했습니다. 에너지 값이 비슷한 상황에서 각각의 x,y,z 가속도 값의 변화량을 확인하기 위해 App 상에서 시각화 했습니다. 그림에 보이는 숫자들은 x,y,z 가속도 값의 표준편차입니다. 걷기의 x,z 표준편차는 크지만, 계단 오르내리기의 변화량은 적음을 확인하였고 이를 활용하여 두 동작을 구분했습니다. 
<br><br><br><br>

![](https://cafeptthumb-phinf.pstatic.net/MjAxNzA4MDJfMzAg/MDAxNTAxNjQzNjAwODM0.pWWiXSGXhakRejnKdOqWBG6kfXDXfpPX8QtglQyU3qgg.C7mOqMxgm1T8GCfGDB1Z_9-2YC98adGEuhVjVYyRZXsg.JPEG.gusdn1460/K-007.jpg?type=w740)
<br><br><br><br>

![](https://cafeptthumb-phinf.pstatic.net/MjAxNzA4MDJfMTMw/MDAxNTAxNjQzNjAxMTEy.g6Y5RM2dcaiB_n1PHt1CvCpaAKTLocaZMdkuS0UZLp0g.c1dBJQL66cTAkcU0KmeSERq8NmHVmO-g-U7cpSYX82Yg.JPEG.gusdn1460/K-008.jpg?type=w740)
내부에서는 가천대학교 전자정보도서관 앞에 위치한 건물 내부에서 데모영상을 제작하여 테스팅을 진행했습니다. 테스팅의 다양성을 표현하기 위해서 외부에서는 핸디소프트 출퇴근 시간에 모든 동작을 이동중에 측정하였습니다. 
<br><br><br><br>

![](https://cafeptthumb-phinf.pstatic.net/MjAxNzA4MDJfNSAg/MDAxNTAxNjQzNjAxMzQ4.n9rrBMM4yNgGZRhGLWJ6A3iG7_tymd8i4iavb0P7XVUg.48Cb09f8v5hAoyV1U6fzw5JD40hMCYSEHBERPNVYqsog.JPEG.gusdn1460/K-009.jpg?type=w740)

