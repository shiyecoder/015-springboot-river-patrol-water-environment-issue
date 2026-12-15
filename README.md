# 河道巡查与水环境问题处置系统

**项目编号** `015`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 015，河道巡查与水环境问题处置系统」。具体材料以回复为准。

## 项目简介

系统用于基层河道和水环境日常管理，维护河流、河段、巡查点、排口、巡查任务、水质记录、问题派单、整改和复查。不接入实时水质设备，数据由巡查员录入。

#### 适用角色

- **河道巡查员**　执行路线、上报问题、录入快速水质数据和照片。
- **河长办调度员**　审核问题、判定级别、分派责任单位和督办。
- **处置单位人员**　接单、填写整改方案、进度、费用和结果。
- **管理员**　维护河段、指标标准、问题类型、部门和权限。

#### 核心功能

- **河道档案**　河流、河段、起止位置、长度、负责人、巡查点、排口和关键设施。
- **巡查模板**　水面漂浮物、岸线垃圾、非法排放、设施损坏、水色异常等检查项。
- **计划任务**　按河段、周期、人员和完成时限生成，支持特殊天气后临时任务。
- **巡查记录**　逐点填写现场情况，可录入 pH、浊度、溶解氧等简化数据。
- **问题上报**　类型、级别、位置、描述、影响范围和证据，相近问题进行重复提醒。
- **调度处置**　选择责任单位、要求、期限和协办单位，重大问题建立督办。
- **整改跟踪**　责任单位分阶段上报进度，记录处置人数、物资、结果和图片。
- **复查关闭**　复查员对现场和水质重新记录，不合格时驳回继续整改。

所有列表使用服务端分页，默认每页 10 条，可切换 20/50 条。切换筛选条件后页码回到第 1 页。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

系统按河段、问题类型和时间窗口统计重复出现次数，把排污、漂浮物、岸线破损等复发问题聚合为热点，给出需要专项治理的河段清单。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **处置任务台**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **复核销号页**　单独呈现“问题复发热点识别”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

移动端优先支持查询、审批、签到、现场录入、拍照上传和查看消息。复杂统计与批量配置保留桌面端入口。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态与规则**

- **问题**　待确认→待派单→处置中→待复查→已关闭，可转为无效上报。
- 重大问题必须上传临时措施，未完成不允许等待长期方案。
- 处置人不能审核自己提交的复查结果，状态变更全部记录日志。

- **主流程**　巡查登记→问题研判→任务派发→现场处置→复核销号。

#### 系统设计

**技术要求**

现场图片、视频截图、水质检测附件和整改凭证使用上传组件。可使用地图坐标展示巡查点与问题分布，不要求实时轨迹。

#### 可演示的业务场景

**统计与验收**

统计巡查完成率、河段问题数、问题类型、处置时效、逾期率、复查通过率和水质趋势。验收覆盖周期/临时任务、快速水质录入、重复上报提醒、重大问题督办、逾期预警和复查驳回。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/015/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/015/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/015/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/015/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/015/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/015/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/015/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/015/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/015/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/015/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/015/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/015/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/015/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/015/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/015/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/015/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/015/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/015/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/015/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/015/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「领取项目 015」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
