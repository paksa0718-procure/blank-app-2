#######################
# Import libraries
import streamlit as st
import pandas as pd
import altair as alt
import plotly.express as px

#######################
# Page configuration
st.set_page_config(
    page_title="US Population Dashboard",
    page_icon="🏂",
    layout="wide",
    initial_sidebar_state="expanded")

alt.themes.enable("default")

#######################
# CSS styling
st.markdown("""
<style>

[data-testid="block-container"] {
    padding-left: 2rem;
    padding-right: 2rem;
    padding-top: 1rem;
    padding-bottom: 0rem;
    margin-bottom: -7rem;
}

[data-testid="stVerticalBlock"] {
    padding-left: 0rem;
    padding-right: 0rem;
}

[data-testid="stMetric"] {
    background-color: #393939;
    text-align: center;
    padding: 15px 0;
}

[data-testid="stMetricLabel"] {
  display: flex;
  justify-content: center;
  align-items: center;
}

[data-testid="stMetricDeltaIcon-Up"] {
    position: relative;
    left: 38%;
    -webkit-transform: translateX(-50%);
    -ms-transform: translateX(-50%);
    transform: translateX(-50%);
}

[data-testid="stMetricDeltaIcon-Down"] {
    position: relative;
    left: 38%;
    -webkit-transform: translateX(-50%);
    -ms-transform: translateX(-50%);
    transform: translateX(-50%);
}

</style>
""", unsafe_allow_html=True)


#######################
# Load data
df_reshaped = pd.read_excel('fake_data_100.xlsx', engine="openpyxl")


#######################
# Sidebar
#######################
# Sidebar
with st.sidebar:
    st.title("개혁과제 대시보드")
    st.caption("필터를 적용하면 전체 차트/표가 동기화됩니다.")

    # 데이터 참조 (이름 정리)
    df = df_reshaped.copy()

    # ---- 공통: 날짜 파싱 (처리기한) ----
    if "처리기한" in df.columns:
        # to_datetime (오류는 NaT로)
        df["처리기한_dt"] = pd.to_datetime(df["처리기한"], errors="coerce")
        # 연/월 파생
        df["처리기한_연"] = df["처리기한_dt"].dt.year
        df["처리기한_월"] = df["처리기한_dt"].dt.month

        # 기간 선택: 연/월(옵션)
        years = sorted([int(y) for y in df["처리기한_연"].dropna().unique()])
        sel_years = st.multiselect("연도 선택", years, default=years)

        # 월 선택 (1~12)
        months_avail = sorted([int(m) for m in df.loc[df["처리기한_연"].isin(sel_years), "처리기한_월"].dropna().unique()])
        default_months = months_avail if months_avail else list(range(1,13))
        sel_months = st.multiselect("월 선택", list(range(1,13)), default=default_months)
    else:
        st.info("📅 ‘처리기한’ 컬럼이 없어 기간 필터는 비활성화됩니다.")
        sel_years, sel_months = [], []

    # ---- 진행상황 필터 ----
    if "진행상황" in df.columns:
        status_unique = df["진행상황"].dropna().unique().tolist()
        sel_status = st.multiselect("진행상황", status_unique, default=status_unique)
    else:
        sel_status = []
        st.info("⏱️ ‘진행상황’ 컬럼이 없어 상태 필터는 비활성화됩니다.")

    # ---- 조직/부서 관련 필터 ----
    # 소속
    if "소속" in df.columns:
        dept_unique = df["소속"].dropna().unique().tolist()
        sel_dept = st.multiselect("소속(주관부서)", dept_unique, default=dept_unique)
    else:
        sel_dept = []
    # 담당과
    if "담당과" in df.columns:
        team_unique = df["담당과"].dropna().unique().tolist()
        sel_team = st.multiselect("담당과", team_unique, default=team_unique)
    else:
        sel_team = []
    # 협업 타부처
    if "부처협업 타부처" in df.columns:
        coop_unique = df["부처협업 타부처"].dropna().unique().tolist()
        sel_coop = st.multiselect("협업 부처", coop_unique, default=coop_unique)
    else:
        sel_coop = []

    # ---- 색상 테마 선택 ----
    theme = st.selectbox("색상 테마", ["default", "dark", "viridis", "blues"])
    # (참고) 차트에서 theme 값으로 색상 팔레트/스케일을 분기해 사용하세요.

    # ---- 필터 적용 ----
    filtered = df.copy()
    # 기간
    if "처리기한_dt" in filtered.columns and sel_years and sel_months:
        filtered = filtered[
            filtered["처리기한_연"].isin(sel_years) &
            filtered["처리기한_월"].isin(sel_months)
        ]
    # 진행상황
    if "진행상황" in filtered.columns and sel_status:
        filtered = filtered[filtered["진행상황"].isin(sel_status)]
    # 소속
    if "소속" in filtered.columns and sel_dept:
        filtered = filtered[filtered["소속"].isin(sel_dept)]
    # 담당과
    if "담당과" in filtered.columns and sel_team:
        filtered = filtered[filtered["담당과"].isin(sel_team)]
    # 협업 타부처
    if "부처협업 타부처" in filtered.columns and sel_coop:
        filtered = filtered[filtered["부처협업 타부처"].isin(sel_coop)]

    # 전역 사용을 위해 저장
    st.session_state["theme"] = theme
    st.session_state["filtered_df"] = filtered

    # 요약 안내
    st.divider()
    st.metric("현재 필터 적용 건수", len(filtered))
    if "처리기한_dt" in filtered.columns:
        nearest = filtered["처리기한_dt"].dropna().sort_values().head(1)
        if not nearest.empty:
            st.caption(f"가장 가까운 처리기한: **{nearest.iloc[0].date()}**")



#######################
# Plots



#######################
# Dashboard Main Panel
col = st.columns((1.5, 4.5, 2), gap='medium')

#######################
# Dashboard Main Panel
col = st.columns((1.5, 4.5, 2), gap='medium')

with col[0]:
    st.subheader("📌 개혁과제 요약 지표")

    df = st.session_state.get("filtered_df", pd.DataFrame())

    if df.empty:
        st.warning("⚠️ 선택된 조건에 맞는 데이터가 없습니다.")
    else:
        # --- 전체 과제 수
        total_tasks = len(df)

        # --- 진행상황 분포
        if "진행상황" in df.columns:
            status_counts = df["진행상황"].value_counts().to_dict()
            complete = status_counts.get("완료", 0)
            smooth = status_counts.get("원활", 0)
            delayed = status_counts.get("지연", 0)
            stopped = status_counts.get("중단", 0)

            complete_rate = round((complete / total_tasks) * 100, 1) if total_tasks else 0
            delayed_rate = round((delayed / total_tasks) * 100, 1) if total_tasks else 0
            stopped_rate = round((stopped / total_tasks) * 100, 1) if total_tasks else 0
        else:
            complete = smooth = delayed = stopped = 0
            complete_rate = delayed_rate = stopped_rate = 0

        # --- 메트릭 박스 표시
        st.metric("전체 개혁과제 수", f"{total_tasks:,} 건")
        st.metric("완료율", f"{complete_rate}%")
        st.metric("지연율", f"{delayed_rate}%")
        st.metric("중단율", f"{stopped_rate}%")

        st.divider()

        # --- 다가오는 마감 기한 (30일 이내)
        if "처리기한_dt" in df.columns:
            today = pd.Timestamp.today()
            upcoming = df[(df["처리기한_dt"] >= today) &
                          (df["처리기한_dt"] <= today + pd.Timedelta(days=30))]
            upcoming_sorted = upcoming.sort_values("처리기한_dt").head(5)

            st.markdown("⏳ **30일 이내 마감 예정 과제**")
            if not upcoming_sorted.empty:
                for _, row in upcoming_sorted.iterrows():
                    st.write(f"- {row['개혁과제']} ({row['소속']}, {row['처리기한_dt'].date()})")
            else:
                st.caption("✅ 30일 이내 마감 예정 과제가 없습니다.")



with col[1]:



with col[2]: