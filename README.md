<div align="center">

# 李瑞龙 · LIRUILONGS

**平台工程 · 可观测性 · AIOps**

把「这台机器为什么慢」做成一条能被证据复核的结论，而不是一段聊天记录。

[博客](https://liruilongs.github.io/) · [CSDN](https://liruilong.blog.csdn.net/) · [Gitee](https://gitee.com/liruilonger) · [Email](mailto:1224965096@qq.com)

</div>

## 在做的事

| 项目 | 是什么 | 技术 |
|---|---|---|
| **[aiops-kernel](https://github.com/LIRUILONGS/aiops-kernel)**<br>OpsAGI | 多 Agent 协作的 AIOps 内核：规划器拆可证伪假设、指挥官派活、四个分析师分面取证，收尾交一份过代码校验的结构化结论（根因、证据、置信度、建议动作）。写操作只有一条通道，且要能力租约放行。 | Go · GraphQL · React · pgvector |
| **[cann-ebpf](https://github.com/LIRUILONGS/cann-ebpf)** | 昇腾 CANN 宿主机侧的可观测工具：用 eBPF 看 NPU 相关的调度、IO 与驱动路径，异常时给出诊断线索。 | Go · eBPF · Ascend |
| **[npu-top](https://github.com/LIRUILONGS/npu-top)** | 零依赖的终端面板，同时盯 vLLM 与昇腾 NPU 的实时状态。 | Python · TUI |

这三个是同一条线：**先能看见，再能判断**。NPU 上的黑盒太多，先把数据取出来；取出来之后，判断得让别人能复核。

## Star 较多的几个

早几年写的，按 Star 排。方向偏应用与视觉。

| 项目 | 是什么 | Star |
|---|---|---|
| **[hros](https://github.com/LIRUILONGS/hros)** | 本科毕设做的 HR 系统，在「微人事」基础上扩展了考勤、奖惩、培训、工资账套与统计图表，Spring Security 做 RBAC 动态权限。论文、答辩稿、部署包和 SQL 都在库里。 | [![](https://img.shields.io/github/stars/LIRUILONGS/hros?style=flat-square)](https://github.com/LIRUILONGS/hros/stargazers) |
| **[HROS-UI](https://github.com/LIRUILONGS/HROS-UI)** | hros 的前端，Vue + Element 的 MVVM 实现，与后端完全分离。 | [![](https://img.shields.io/github/stars/LIRUILONGS/HROS-UI?style=flat-square)](https://github.com/LIRUILONGS/HROS-UI/stargazers) |
| **[adaface](https://github.com/LIRUILONGS/adaface)** | 把 AdaFace 包成服务，用来提取人脸特征向量。 | [![](https://img.shields.io/github/stars/LIRUILONGS/adaface?style=flat-square)](https://github.com/LIRUILONGS/adaface/stargazers) |
| **[Wav2Lip-GFPGAN_Python_Demo](https://github.com/LIRUILONGS/Wav2Lip-GFPGAN_Python_Demo)** | 高质量唇形同步 Demo（基于上游开源项目，非原创）。 | [![](https://img.shields.io/github/stars/LIRUILONGS/Wav2Lip-GFPGAN_Python_Demo?style=flat-square)](https://github.com/LIRUILONGS/Wav2Lip-GFPGAN_Python_Demo/stargazers) |
| **[mtcnn_demo](https://github.com/LIRUILONGS/mtcnn_demo)** | 人脸数据集筛选服务：MTCNN 检出人脸，Hopenet 给姿态欧拉角，拉普拉斯方差判模糊，按阈值挑出合格的训练样本；有 HTTP 与 Redis 队列两种版本。 | [![](https://img.shields.io/github/stars/LIRUILONGS/mtcnn_demo?style=flat-square)](https://github.com/LIRUILONGS/mtcnn_demo/stargazers) |
| **[demo](https://github.com/LIRUILONGS/demo)** | 轻量前后端分离的网页版聊天 Demo（Spring Boot + WebSocket + Vue，前端见 [Demo_UI](https://github.com/LIRUILONGS/Demo_UI)）。 | [![](https://img.shields.io/github/stars/LIRUILONGS/demo?style=flat-square)](https://github.com/LIRUILONGS/demo/stargazers) |
| **[Head-posture-detection](https://github.com/LIRUILONGS/Head-posture-detection-dlib-opencv-)** | 用 dlib + OpenCV 做头部姿态检测的 Demo。 | [![](https://img.shields.io/github/stars/LIRUILONGS/Head-posture-detection-dlib-opencv-?style=flat-square)](https://github.com/LIRUILONGS/Head-posture-detection-dlib-opencv-/stargazers) |
| **[SSM-Vue-](https://github.com/LIRUILONGS/SSM-Vue-)** | SSM（Spring + SpringMVC + MyBatis）配 Vue 的前后端分离 Demo。 | [![](https://img.shields.io/github/stars/LIRUILONGS/SSM-Vue-?style=flat-square)](https://github.com/LIRUILONGS/SSM-Vue-/stargazers) |
| **[rtsp2hls-M3U8](https://github.com/LIRUILONGS/rtsp2hls-M3U8)** | 摄像头 RTSP 用 FFmpeg 转 HLS，生成 m3u8 推到 nginx 给前端播放。 | [![](https://img.shields.io/github/stars/LIRUILONGS/rtsp2hls-M3U8?style=flat-square)](https://github.com/LIRUILONGS/rtsp2hls-M3U8/stargazers) |
| **[Hikvision-sdk-Integration](https://github.com/LIRUILONGS/Hikvision-sdk-Integration)** | 调海康 SDK 远程改摄像头配置，定时抓图并通过 FTP 回传。 | [![](https://img.shields.io/github/stars/LIRUILONGS/Hikvision-sdk-Integration?style=flat-square)](https://github.com/LIRUILONGS/Hikvision-sdk-Integration/stargazers) |

## 在写什么

博客「[山河已无恙](https://liruilongs.github.io/)」写了 470 多篇，主要几条线：

- **eBPF / 内核可观测性** —— [BPF-eBPF 开发路线](https://liruilongs.github.io/categories/BPF/)：BCC 入门 → libbpf 与 CO-RE → ebpf-go 工程集成，外加把 Grimlock 这类内核安全论文读进 Agent 场景
- **AI Agent 与 AIOps** —— [AI Agent](https://liruilongs.github.io/categories/AI-Agent/) 分类下的论文学习与工程笔记：XOA、FMOS、Fuyun、GEO 数据污染
- **Kubernetes / Linux 运维** —— [Kubernetes](https://liruilongs.github.io/tags/Kubernetes/)、Ceph、Ansible、OpenShift、BIND9，踩过的坑都留了记录

## 技术栈

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![eBPF](https://img.shields.io/badge/eBPF-1F425F?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Ceph](https://img.shields.io/badge/Ceph-EF5C55?style=flat-square&logo=ceph&logoColor=white)

## 认证与社区

CKA · RHCA · RHCE

CSDN / 51CTO 博客专家 · InfoQ / 阿里云社区签约作者 · 腾讯云开发者内容共创官 · 华为云云享专家

<div align="center"><sub>爱自己，是终生浪漫的开始</sub></div>
