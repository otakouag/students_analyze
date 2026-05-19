# student-eval-report

## Description
全班学生综合素质评价报告系统。基于学生原始数据和评价数据，生成可视化的班级综合素质评价报告，包含班级总览统计、学生搜索列表、个人详情页（基本信息、学科成绩、核心素质雷达图、期末综合评语、下学期建议）。

## When to Use
- 当用户需要查看或生成全班学生综合素质评价报告时
- 当用户需要查看某个学生的综合素质评价详情时
- 当用户提到"学生评价"、"综合素质报告"、"评价报告"等关键词时

## Data Files
- `Case-Student-Eval/学生数据/students-raw-data.json` — 学生原始数据（出勤、成绩、课堂行为、教师观察等）
- `Case-Student-Eval/学生数据/students-evaluated-data.json` — 包含核心素质评分、期末评语和下学期建议的完整评价数据

## Steps

1. 读取 `Case-Student-Eval/学生数据/students-evaluated-data.json` 获取完整评价数据
2. 使用 `show_widget` 展示报告，传入 `widget_path` 和 `widget_data`：
   ```
   widget_path: "Case-Student-Eval/assets/report.html"
   widget_data: <students-evaluated-data.json 的内容>
   ```
3. 如果需要为新增学生生成评价，参考已有学生的评价格式，基于学生原始数据生成：
   - **核心素质评估**（7项，每项 0-100 分）：知识掌握、计算思维、阅读理解、写作表达、沟通协作、创新思维、动手实践
   - **期末综合评语**：基于教师观察、课堂表现、考试成绩、特殊事件综合撰写
   - **下学期建议**：针对学生薄弱项给出 4-5 条具体改进建议

## Widget

### report.html
- **When**: 用户请求查看学生评价报告时
- **How**: `show_widget` 传入 `widget_path: "Case-Student-Eval/assets/report.html"` 和评价数据
- **Features**:
  - 顶部紫色渐变头部：学校名称、班级、学期、班主任
  - 统计卡片：学生人数、平均出勤率、作业完成率、优秀学生数
  - 搜索框：按姓名/学号搜索过滤
  - 学生列表卡片：头像、姓名、学号、职务、平均分
  - 学生详情页：基本信息、出勤率/作业完成率、学科成绩表（含等级）、核心素养雷达图（Canvas绘制）、期末综合评语、下学期建议
- **Data Format**: 见 `students-evaluated-data.json` 结构
