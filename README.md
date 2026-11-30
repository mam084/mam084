# Hi, I'm Matthew

Data scientist in San Diego with an M.S. in Data Science from UC San Diego and a B.S. in Applied Mathematics from UC Santa Cruz. I take messy, real-world data all the way to tools people use: models tested on data they've never seen, pipelines that refresh themselves, and apps with a person in the loop where it matters.

I'm especially interested in clean energy and game analytics. Portfolio: **[mam084.github.io/portfolio](https://mam084.github.io/portfolio/)**

## Main work

**[Court Scheduler](https://github.com/mam084/court-scheduler)**
In production for my volleyball club: schedules 30 teams and 9 local programs (about 80 practices a week) across 7 courts with a two-stage OR-Tools CP-SAT model. Reads the club's forms and handwritten court sheets, flags trade-offs for an admin instead of silently breaking rules, and syncs published schedules to Google Calendar. Python, Streamlit, Supabase, 287 tests.

**[Solar Performance Monitor](https://github.com/mam084/solar-performance-monitor)** · [live](https://solar-performance-monitor.streamlit.app)
Compares what each solar site made with what the weather says it should have, using a calibrated PVWatts physics model plus a gradient-boosted correction that's only used where it wins on held-out data. Found 203 problems across 4 real NREL sites, caught 477 of 480 planted faults in a backtest, and drafts maintenance tickets that a person must approve. Daily GitHub Actions refresh, Snowflake schema.

## More projects

**[Pokémon Champions Team Builder](https://github.com/mam084/pokemon-team-builder)** · [live](https://champions-team-builder.streamlit.app)
Learns from about 1,300 ladder replays a day to build and test competitive teams; every shipped model is checked against newer matches it never saw.

**[Three Houses Class Optimizer](https://github.com/mam084/three-houses-optimizer)** · [live](https://three-houses-optimizer.streamlit.app)
Recommends Fire Emblem: Three Houses class paths and teams with role detection, constraint-aware scoring and stat simulation. 230+ tests and CI.

**[Amazon Review Sentiment & Economic Trends](https://github.com/mam084/amazon-sentiment-economic-trends)**
Team project: a PySpark NLP pipeline on ~30 GB of reviews testing whether consumer sentiment tracks U.S. GDP growth (0.83 AUC on held-out years).

**[ASL Sign Recognition](https://github.com/mam084/asl_recognition)**
Team project: PyTorch CNN and CNN-LSTM models for word-level sign recognition from video, evaluated on unseen signers.

**[Steam Game Success Prediction](https://github.com/mam084/steam-game-success-prediction)** · **[Emissions Explorer](https://github.com/mam084/Emissions_Explorer)** ([live](https://mam084.github.io/Emissions_Explorer/)) · **[Mental Health Forecasting](https://github.com/mam084/Mental_Health_Indicators)**

## Tools

Python · SQL · PySpark · R · pandas · NumPy · scikit-learn · PyTorch · OR-Tools · pvlib · Snowflake · PostgreSQL (Supabase) · NoSQL · Streamlit · D3 · GitHub Actions · Git

## Connect

[Portfolio](https://mam084.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/matthew-mitchell-6794b9254/) · matt_mitchell@mac.com
