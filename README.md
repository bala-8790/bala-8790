import streamlit as st

st.set_page_config(
    page_title="Jonna Bala Mahendra Varma | Portfolio",
    page_icon="👋",
    layout="wide"
)

# --- HEADER ---
st.markdown("<h1 style='text-align: center;'>Hi there, I'm Jonna Bala Mahendra Varma 👋</h1>", unsafe_allow_html=True)
st.markdown("<p style='text-align: center; font-size: 1.2rem; font-weight: bold;'>Data Science & AI Engineer | Backend & Full-Stack ML Developer</p>", unsafe_allow_html=True)

c1, c2, c3, c4, c5 = st.columns([2, 1.5, 1.5, 1.5, 2])
with c2:
    st.badge("Focus: Data Science & AI", color="violet")
with c3:
    st.badge("Open To: SWE & ML Roles", color="green")
with c4:
    st.badge("Location: Hyderabad, India", color="blue")

st.divider()

# --- ABOUT ME ---
st.header("🚀 About Me")
st.write(
    "I am a **B.Tech Computer Science & Engineering (Data Science)** graduate specializing in "
    "**Machine Learning, NLP, and scalable backend APIs**. I enjoy turning raw data and research "
    "architectures into production-ready web applications."
)
st.markdown("""
- 🔭 **Currently Building:** End-to-end ML pipelines, RAG-based systems, and real-time intelligent web apps.
- 🧠 **Deep Diving Into:** Feature selection, regularization (`Ridge`, `Lasso`, `ElasticNet`), Transformer architectures, and AI agent workflows.
- 🦅 **Fun Fact:** Former **NCC Cadet (1T CTR)**—I bring discipline, leadership, and structured problem-solving to my code.
- 💬 **Ask me about:** Python, Scikit-learn, FastAPI, Streamlit, and deploying ML models.
""")

st.divider()

# --- TECHNICAL ECOSYSTEM ---
st.header("💻 Technical Ecosystem")

skills = {
    "Languages": ["Python", "C++", "SQL", "HTML5", "CSS3"],
    "ML & Scientific Computing": ["Scikit-learn", "SciPy", "Pandas", "NumPy", "HuggingFace"],
    "AI, APIs & Frameworks": ["FastAPI", "Streamlit", "Gemini AI", "FAISS"],
    "Developer Tools": ["Git", "GitHub", "VS Code", "Jupyter"],
}

for category, items in skills.items():
    col_label, col_items = st.columns([1.2, 4])
    with col_label:
        st.markdown(f"**{category}**")
    with col_items:
        st.markdown(" ".join([f"`{item}`" for item in items]))

st.divider()

# --- FEATURED PROJECTS ---
st.header("🛠️ Featured Engineering Projects")

with st.container(border=True):
    st.subheader("🌾 Paddy Yield Predictor (`paddy_yeild_predictor`)")
    st.caption("Regression modeling & feature-selection pipeline deployed as an interactive web app.")
    st.markdown("**Tech:** `Python` `Scikit-learn` `SciPy` `Streamlit`")
    st.markdown("""
    - **Impact:** Achieved an **$R^2$ score of 0.98** on the UCI Paddy Dataset using Multiple Linear Regression with the top 10 engineered features.
    - **Architecture:** Modular preprocessing, statistical feature selection, and low-latency Streamlit inference UI.
    """)

with st.container(border=True):
    st.subheader("🤖 AI E-Commerce Customer Support Chatbot")
    st.caption("Multi-turn conversational AI combining semantic search and transformer-based intent classification.")
    st.markdown("**Tech:** `FastAPI` `DistilBERT` `FAISS`")
    st.markdown("""
    - **Capabilities:** Handles order tracking, cancellations, returns, and reorders across multi-turn conversations.
    - **Architecture:** FastAPI backend powered by `SentenceTransformers`, `FAISS` vector indexing, and `DistilBERT` for accurate intent routing.
    """)

with st.container(border=True):
    st.subheader("🖼️ Image Segmentation & Captioning Web App")
    st.caption("End-to-end computer vision pipeline delivering real-time segmentation and LLM-generated captions.")
    st.markdown("**Tech:** `Python` `Streamlit` `Gemini AI`")
    st.markdown("- **Core Innovation:** Multi-stage image preprocessing paired with Gemini API layers for contextual media descriptions.")
    st.link_button("🔧 View Repository", "https://github.com/bala-8790/app")

with st.container(border=True):
    st.subheader("🏥 Core Health Monitoring Architecture")
    st.caption("Structured backend data pipeline engineered to ingest, validate, and analyze vital biometric logs.")
    st.markdown("**Tech:** `Python` `Pandas` `NumPy`")
    st.markdown("- **Core Innovation:** Modular object-oriented validation pipelines using structured arrays to parse batch records with minimal latency.")
    st.link_button("🔧 View Repository", "https://github.com/bala-8790/healthsystem")

with st.container(border=True):
    st.subheader("🦅 NCC Unit Management Portal")
    st.caption("Administrative dashboard digitizing cadet records, training milestones, and attendance logistics.")
    st.markdown("**Tech:** `HTML5` `CSS3` `Python`")
    st.markdown("- **Impact:** Replaced fragmented manual logs with a clean, fast-indexing web portal designed for unit-level accessibility.")

st.divider()

# --- GITHUB ANALYTICS ---
st.header("📊 GitHub Analytics")
col1, col2 = st.columns(2)
with col1:
    st.image("https://github-readme-stats.vercel.app/api?username=bala-8790&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117")
with col2:
    st.image("https://github-readme-stats.vercel.app/api/top-langs/?username=bala-8790&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117")

st.image("https://streak-stats.demolab.com?user=bala-8790&theme=tokyonight&hide_border=true&background=0D1117")

st.divider()

# --- CONNECT ---
st.header("📬 Let's Connect")
st.link_button("GitHub Profile", "https://github.com/bala-8790")
