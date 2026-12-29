# 极速减肥计划 — 搭建规格

## 规则
- 餐次按时间识别：11:00前早餐，11:00-16:00午餐，16:00-20:00晚餐，其余加餐/饮品。
- 记录方式：拍照或一句话+份量，由 Muse 估算热量(kcal)与蛋白质(g)，不要求用户估克数。
- 三餐为建议卡，不打勾；力量训练是唯一打卡项，展示当日部位、动作与组数（周一胸+三头、周二背+二头、周三腿、周四肩+腹、周五上肢、周末休息，可改）。
- 日期一行展示，不堆叠；界面对比度≥4.5:1，触控目标≥44pt，支持浅色/深色。

## 数据
- settings: startDate, endDate, calorieTarget, calorieMin, calorieMax, proteinTarget, maintenanceEstimate, windowStart, windowEnd, stepsMin, stepsMax, zone2Min, zone2Max, strengthPerWeek, bedtime, sleepHoursTarget
- meals: id, date, mealType, description, kcal, protein, source(user/assistant), createdAt
- weights: date, kg
- checkins: date, itemKey(仅 strength), done
- whoop: date, sleepHours, recoveryScore, steps（只读展示）

## 动作
- addmeal / deletemeal：增删餐食
- getstate：读取全部状态
- setweight：记录体重
- setcheckin：力量打卡
- setwhoopdata：写入步数/睡眠/恢复（只读展示）
- updatesettings：修改目标设置
