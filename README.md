# Data Quality Pipeline – Production Ready

## Overview
- **Target**: claims → claims_clean (99/100)  
- **Technology**: SQL Server (T-SQL)  
- **Features**: Audit trail, dynamic rules, scheduled job, KPI dashboard  
- **Data**: Synthetic (10k rows) – **لا بيانات حقيقية**  

## Quick Start
1. **تشغيل الكود**:
   ```sql
   EXEC dbo.sp_run_dq_pipeline;