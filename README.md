# 基于SpringBoot+Vue的安宁疗护志愿者服务管理系统

**项目编号** `NEW-008`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-008，基于SpringBoot+Vue的安宁疗护志愿者服务管理系统」。具体材料以回复为准。

## 项目简介

建立志愿者档案与技能标签，按患者需求匹配排班，服务后填写记录与家属反馈，自动累计服务时长并生成证明，同时提供志愿者心理支持与督导记录。

安宁疗护志愿者多为社会招募，谁有空、谁擅长什么、这周谁去过哪家，全靠微信群接龙。服务时长无法统计，家属反馈也散落在聊天记录里，机构做项目结项时拿不出台账。

#### 适用角色

- **志愿者**　维护可服务时间与技能、接单、填写服务记录。
- **社工/督导**　审核志愿者、评估患者需求、排班、督导与危机干预。
- **患者家属**　提交服务需求、查看排班、反馈服务感受。
- **机构管理员**　项目管理、时长统计、开具服务证明。

#### 核心功能

**志愿者管理**

- **注册审核**　提交身份与资质，社工审核。
- **技能标签**　陪伴、代购、理发、心理支持等，用于匹配。
- **可服务时间**　按周设置，排班时只显示可服务的人。
- **时长累计**　服务记录提交后自动累加。

**需求与派单**

- **需求建档**　记录患者情况、家庭支持与风险等级。
- **智能匹配**　按技能与时间筛出候选人，社工确认。
- **排班通知**　双方收到小程序通知，可确认或请假。
- **临时调班**　请假时自动推荐替班人选。

**服务与反馈**

- **服务记录**　填写内容、时长、患者状态与发现的问题。
- **家属反馈**　评价服务，需介入时自动生成督导工单。
- **异常上报**　患者病情变化或家庭冲突可即时上报。

**统计与证明**

- **时长排行**　按季度统计志愿者服务时长。
- **服务证明**　生成带机构盖章的 PDF 证明。
- **项目报告**　服务人次、覆盖家庭、满意度。

#### 业务流程与规则

**核心业务流程**

志愿者注册并提交资质，社工审核通过后进入可派单池。家属提交服务需求（陪伴、代购、心理支持），社工评估并建档。社工按技能与时间匹配志愿者，生成排班并通知双方。志愿者上门服务，结束后填写服务记录与时长。家属对本次服务反馈，异常情况转督导介入。按季度汇总时长，生成服务证明与项目报告。

**关键业务规则**

志愿者审核通过前不可被派单。同一志愿者同一时段只能有一个服务任务。服务记录时长超过排班时长 30% 需督导确认。家属反馈标记需介入时，24 小时内必须完成督导记录。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **志愿者**　相关记录包括关联账号、姓名、电话、技能标签、可服务时段描述、累计服务时长、待审核、通过、驳回。
- **服务对象**　相关记录包括患者姓名、年龄、疾病诊断、居住地址、家属联系人、联系电话、服务需求描述。
- **服务任务**　相关记录包括服务对象、志愿者、服务日期、开始、结束、服务类型、待服务、已完成、已取消、爽约。
- **服务记录**　相关记录包括关联任务、服务内容、实际时长、患者状态、发现的问题、提交时间。
- **家属反馈**　相关记录包括关联任务、反馈内容、1 需要督导介入。
- **督导记录**　相关记录包括志愿者、关联任务、个体督导、团体督导、危机干预、督导内容、督导人。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-008/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-008/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-008/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-008/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-008/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-008/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-008/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-008/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-008/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-008/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-008/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-008/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-008/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-008/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-008/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-008/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-008/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-008/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-008/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-008/10.jpg)

### 功能要点

- 志愿者管理

- 需求与派单

- 服务与反馈

- 统计与证明

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-008」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
