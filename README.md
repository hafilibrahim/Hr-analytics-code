# PeopleSignal — HR Intelligence Platform
## Upgraded Edition

A production-grade HR analytics dashboard with predictive turnover modeling, 
retention strategy generation, and a premium redesigned UI.

### What's New in This Version

**Frontend Overhaul**
- Fully redesigned with Syne + Outfit + IBM Plex Mono typefaces
- Sidebar navigation with 5 dedicated views
- Animated ambient background with subtle grid overlay
- KPI cards with animated counting values
- Donut chart showing risk band distribution
- Employee drawer with risk gauge, driver chips, and action cards
- Full-featured table: search, multi-filter, pagination (15/page), sortable columns
- Scenario Lab with live sliders + sticky result panel
- Upload panel with drag-and-drop zone and progress bar
- Real-time API status indicator in sidebar

**Functionality Improvements**
- Employee search by name, department, or role
- Filter by department, risk band, and minimum score simultaneously
- Sortable table columns (Risk Score, Tenure)
- Paginated results (15 per page)
- Scenario slider UI — no manual number entry needed
- Persistent drawer for employee detail without leaving the list

### Setup

Install dependencies:
```powershell
pip install -r backend\requirements.txt
```

Generate demo data (optional):
```powershell
cd backend
python scripts\generate_sample_data.py
```

Start backend:
```powershell
cd backend
uvicorn app.main:app --reload
```

Serve frontend (any static server):
```powershell
cd frontend
python -m http.server 5173
```

Open: http://127.0.0.1:5173

API docs: http://127.0.0.1:8000/docs

### Custom Data Path
```powershell
$env:HR_ANALYTICS_DATA_PATH = "C:\path\to\employees.csv"
```
