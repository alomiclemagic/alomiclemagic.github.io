import { useState, useEffect } from "react";

const SYSTEMS = [
  {
    id: "morning",
    emoji: "🌅",
    title: "Morning Flow",
    subtitle: "Start every day with calm",
    color: "#E8956D",
    bg: "#FFF5EF",
    questions: [
      "What time do you (ideally) wake up?",
      "What are the 3 things that MUST happen before you leave home?",
      "What's one thing just for YOU in the morning (even 5 minutes)?",
      "What's the biggest morning chaos trigger you want to fix?",
    ],
  },
  {
    id: "weekly",
    emoji: "📋",
    title: "Weekly Rhythm",
    subtitle: "Your week, on your terms",
    color: "#7B9E87",
    bg: "#F0F6F2",
    questions: [
      "Which day do you plan your week?",
      "What are your non-negotiable weekly tasks (groceries, laundry, etc.)?",
      "Which day is your hardest? What would make it easier?",
      "What do you want more of in your week?",
    ],
  },
  {
    id: "emergency",
    emoji: "🛡️",
    title: "Emergency Protocol",
    subtitle: "Ready for anything",
    color: "#C17B74",
    bg: "#FDF0EF",
    questions: [
      "Who are your 3 emergency contacts (name + role)?",
      "Where are your important documents kept?",
      "What's your backup plan if you're sick or unavailable?",
      "What does your child's school need to know in an emergency?",
    ],
  },
  {
    id: "budget",
    emoji: "💛",
    title: "Money Rhythm",
    subtitle: "Calm finances, not shame",
    color: "#C9A84C",
    bg: "#FDFAEE",
    questions: [
      "When do you get paid and what bills are due that week?",
      "What are your 3 non-negotiable monthly expenses?",
      "What's one money habit you want to build?",
      "What would financial breathing room look like for you?",
    ],
  },
  {
    id: "selfcare",
    emoji: "🌸",
    title: "Self-Care Shield",
    subtitle: "You can't pour from empty",
    color: "#A67FA8",
    bg: "#F8F0F9",
    questions: [
      "What fills your cup? (Even tiny things count)",
      "When in your week can you protect 30 minutes just for you?",
      "Who can you ask for help without guilt?",
      "What does 'good enough' look like on hard days?",
    ],
  },
];

const STORAGE_KEY = "mom-os-systems";

async function generateSystem(systemTitle, answers, questions) {
  const prompt = `You are a warm, practical life coach for overwhelmed moms. A mom just answered some questions to build her "${systemTitle}" system. 

Her answers:
${questions.map((q, i) => `Q: ${q}\nA: ${answers[i] || "Not answered"}`).join("\n\n")}

Write her a personalized, actionable "${systemTitle}" system. Format it as:
1. A warm 1-sentence affirmation (just for her)
2. Her System Steps (3-6 numbered steps, specific to her answers)
3. Her Trigger Phrase (a short phrase she says to herself to START this system)
4. Her "Good Enough" version (what this looks like on hard days, in 1 sentence)

Keep it warm, practical, and specific to HER answers. No fluff. She's a real mom with real constraints. Make her feel seen.`;

  const response = await fetch("https://api.anthropic.com/v1/messages", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      model: "claude-sonnet-4-20250514",
      max_tokens: 1000,
      messages: [{ role: "user", content: prompt }],
    }),
  });
  const data = await response.json();
  return data.content[0].text;
}

export default function MomOS() {
  const [screen, setScreen] = useState("home"); // home | builder | result | dashboard
  const [activeSystem, setActiveSystem] = useState(null);
  const [answers, setAnswers] = useState([]);
  const [currentQ, setCurrentQ] = useState(0);
  const [currentAnswer, setCurrentAnswer] = useState("");
  const [generatedSystem, setGeneratedSystem] = useState("");
  const [loading, setLoading] = useState(false);
  const [savedSystems, setSavedSystems] = useState({});
  const [showSaved, setShowSaved] = useState(null);

  useEffect(() => {
    try {
      const load = async () => {
        const result = await window.storage.get(STORAGE_KEY);
        if (result) setSavedSystems(JSON.parse(result.value));
      };
      load();
    } catch {}
  }, []);

  const saveSystems = async (updated) => {
    setSavedSystems(updated);
    try {
      await window.storage.set(STORAGE_KEY, JSON.stringify(updated));
    } catch {}
  };

  const startSystem = (sys) => {
    setActiveSystem(sys);
    setAnswers([]);
    setCurrentQ(0);
    setCurrentAnswer("");
    setScreen("builder");
  };

  const nextQuestion = () => {
    const newAnswers = [...answers];
    newAnswers[currentQ] = currentAnswer;
    setAnswers(newAnswers);
    setCurrentAnswer("");
    if (currentQ + 1 < activeSystem.questions.length) {
      setCurrentQ(currentQ + 1);
    } else {
      buildSystem(newAnswers);
    }
  };

  const buildSystem = async (finalAnswers) => {
    setScreen("result");
    setLoading(true);
    setGeneratedSystem("");
    try {
      const text = await generateSystem(
        activeSystem.title,
        finalAnswers,
        activeSystem.questions
      );
      setGeneratedSystem(text);
      const updated = {
        ...savedSystems,
        [activeSystem.id]: {
          text,
          answers: finalAnswers,
          date: new Date().toLocaleDateString(),
        },
      };
      saveSystems(updated);
    } catch {
      setGeneratedSystem(
        "Oops — something went wrong. Your answers are safe. Please try again!"
      );
    }
    setLoading(false);
  };

  const progress = activeSystem
    ? ((currentQ / activeSystem.questions.length) * 100).toFixed(0)
    : 0;

  const completedCount = Object.keys(savedSystems).length;

  return (
    <div style={styles.shell}>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=DM+Sans:wght@300;400;500&display=swap');
        * { box-sizing: border-box; margin: 0; padding: 0; }
        ::placeholder { color: #C4A882; }
        textarea:focus, input:focus { outline: none; }
        .card-hover { transition: transform 0.2s, box-shadow 0.2s; cursor: pointer; }
        .card-hover:hover { transform: translateY(-3px); box-shadow: 0 8px 24px rgba(0,0,0,0.12); }
        .btn-primary { transition: transform 0.15s, opacity 0.15s; cursor: pointer; }
        .btn-primary:hover { transform: scale(1.02); opacity: 0.93; }
        .btn-primary:active { transform: scale(0.98); }
        .fade-in { animation: fadeIn 0.5s ease forwards; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(16px); } to { opacity: 1; transform: translateY(0); } }
        .pulse { animation: pulse 2s infinite; }
        @keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.5; } }
        .system-text { white-space: pre-wrap; line-height: 1.75; }
      `}</style>

      {/* HOME */}
      {screen === "home" && (
        <div style={styles.page} className="fade-in">
          <div style={styles.header}>
            <div style={styles.logoRow}>
              <span style={styles.logo}>Mom OS</span>
              <span style={styles.logoTag}>by alo.micle.magic</span>
            </div>
            <p style={styles.heroSub}>
              Your life, systemized. Built by you, for you.
            </p>
            <div style={styles.heroQuote}>
              "You don't need more willpower.<br />You need better systems."
            </div>
            {completedCount > 0 && (
              <div style={styles.progressPill}>
                ✨ {completedCount} of 5 systems built
              </div>
            )}
          </div>

          <p style={styles.sectionLabel}>Choose a system to build →</p>

          <div style={styles.cardGrid}>
            {SYSTEMS.map((sys) => {
              const done = savedSystems[sys.id];
              return (
                <div
                  key={sys.id}
                  className="card-hover"
                  style={{ ...styles.systemCard, background: sys.bg, borderLeft: `4px solid ${sys.color}` }}
                  onClick={() => done ? setShowSaved(sys.id) : startSystem(sys)}
                >
                  <div style={styles.cardTop}>
                    <span style={styles.cardEmoji}>{sys.emoji}</span>
                    {done && <span style={{ ...styles.doneBadge, background: sys.color }}>✓ Done</span>}
                  </div>
                  <div style={{ ...styles.cardTitle, color: sys.color }}>{sys.title}</div>
                  <div style={styles.cardSub}>{sys.subtitle}</div>
                  {done && (
                    <div style={styles.cardAction}>View or rebuild →</div>
                  )}
                </div>
              );
            })}
          </div>

          <div style={styles.footer}>
            <p style={styles.footerText}>💙 Built with love for single moms everywhere</p>
            <a href="https://alomiclemagic.github.io" target="_blank" style={styles.footerLink}>
              alomiclemagic.github.io
            </a>
          </div>
        </div>
      )}

      {/* SAVED SYSTEM VIEW */}
      {screen === "home" && showSaved && (
        <div style={styles.overlay} onClick={() => setShowSaved(null)}>
          <div style={styles.modal} onClick={(e) => e.stopPropagation()}>
            <div style={styles.modalHeader}>
              <span>{SYSTEMS.find(s => s.id === showSaved)?.emoji} {SYSTEMS.find(s => s.id === showSaved)?.title}</span>
              <button style={styles.closeBtn} onClick={() => setShowSaved(null)}>✕</button>
            </div>
            <p style={{ ...styles.systemText, ...styles.system_text_style }}>
              {savedSystems[showSaved]?.text}
            </p>
            <p style={styles.savedDate}>Built on {savedSystems[showSaved]?.date}</p>
            <button
              className="btn-primary"
              style={styles.rebuildBtn}
              onClick={() => { setShowSaved(null); startSystem(SYSTEMS.find(s => s.id === showSaved)); }}
            >
              Rebuild this system
            </button>
          </div>
        </div>
      )}

      {/* BUILDER */}
      {screen === "builder" && activeSystem && (
        <div style={styles.page} className="fade-in">
          <button style={styles.backBtn} onClick={() => setScreen("home")}>← Back</button>

          <div style={{ ...styles.builderHeader, background: activeSystem.bg, borderBottom: `3px solid ${activeSystem.color}` }}>
            <span style={styles.builderEmoji}>{activeSystem.emoji}</span>
            <div style={{ ...styles.builderTitle, color: activeSystem.color }}>{activeSystem.title}</div>
            <div style={styles.builderSub}>{activeSystem.subtitle}</div>
          </div>

          {/* Progress bar */}
          <div style={styles.progressBar}>
            <div style={{ ...styles.progressFill, width: `${progress}%`, background: activeSystem.color }} />
          </div>
          <p style={styles.progressText}>Question {currentQ + 1} of {activeSystem.questions.length}</p>

          <div style={styles.questionCard} className="fade-in" key={currentQ}>
            <p style={styles.questionText}>{activeSystem.questions[currentQ]}</p>
            <textarea
              style={styles.textarea}
              placeholder="Type your answer here... be honest, this is just for you 💙"
              value={currentAnswer}
              onChange={(e) => setCurrentAnswer(e.target.value)}
              rows={4}
              autoFocus
            />
            <button
              className="btn-primary"
              style={{
                ...styles.nextBtn,
                background: currentAnswer.trim() ? activeSystem.color : "#D4C5B8",
                cursor: currentAnswer.trim() ? "pointer" : "default",
              }}
              onClick={nextQuestion}
              disabled={!currentAnswer.trim()}
            >
              {currentQ + 1 === activeSystem.questions.length ? "✨ Build My System" : "Next →"}
            </button>
          </div>

          {currentQ > 0 && (
            <div style={styles.prevAnswers}>
              <p style={styles.prevLabel}>Your answers so far:</p>
              {answers.slice(0, currentQ).map((a, i) => (
                <div key={i} style={styles.prevItem}>
                  <span style={styles.prevQ}>{activeSystem.questions[i]}</span>
                  <span style={styles.prevA}>{a}</span>
                </div>
              ))}
            </div>
          )}
        </div>
      )}

      {/* RESULT */}
      {screen === "result" && (
        <div style={styles.page} className="fade-in">
          {loading ? (
            <div style={styles.loadingState}>
              <div style={styles.loadingEmoji} className="pulse">✨</div>
              <p style={styles.loadingText}>Building your personal system...</p>
              <p style={styles.loadingSubtext}>Making it just for you</p>
            </div>
          ) : (
            <>
              <div style={{ ...styles.resultHeader, background: activeSystem?.bg }}>
                <span style={styles.resultEmoji}>{activeSystem?.emoji}</span>
                <div style={{ ...styles.resultTitle, color: activeSystem?.color }}>
                  Your {activeSystem?.title}
                </div>
                <div style={styles.resultSub}>Your personal system is ready 🎉</div>
              </div>

              <div style={styles.systemBox} className="system-text">
                {generatedSystem}
              </div>

              <div style={styles.resultActions}>
                <button
                  className="btn-primary"
                  style={{ ...styles.actionBtn, background: activeSystem?.color }}
                  onClick={() => setScreen("home")}
                >
                  ← Build Another System
                </button>
                <button
                  className="btn-primary"
                  style={{ ...styles.actionBtnOutline, borderColor: activeSystem?.color, color: activeSystem?.color }}
                  onClick={() => {
                    navigator.clipboard?.writeText(generatedSystem);
                    alert("System copied to clipboard!");
                  }}
                >
                  Copy System
                </button>
              </div>

              <div style={styles.upsellBox}>
                <p style={styles.upsellTitle}>Want all 5 systems as a printable kit?</p>
                <p style={styles.upsellText}>Get the Mom OS Starter Kit — beautiful templates, done-for-you examples, and your personal systems all in one place.</p>
                <a
                  href="https://alomiclemagic.github.io"
                  target="_blank"
                  style={styles.upsellBtn}
                  className="btn-primary"
                >
                  Get the Full Kit →
                </a>
              </div>
            </>
          )}
        </div>
      )}
    </div>
  );
}

const styles = {
  shell: {
    fontFamily: "'DM Sans', sans-serif",
    background: "#FBF7F2",
    minHeight: "100vh",
    color: "#3D2E22",
  },
  page: {
    maxWidth: 480,
    margin: "0 auto",
    padding: "24px 20px 48px",
  },
  header: {
    textAlign: "center",
    paddingBottom: 28,
  },
  logoRow: {
    display: "flex",
    alignItems: "baseline",
    justifyContent: "center",
    gap: 8,
    marginBottom: 8,
  },
  logo: {
    fontFamily: "'Playfair Display', serif",
    fontSize: 36,
    fontWeight: 700,
    color: "#C17B74",
    letterSpacing: "-1px",
  },
  logoTag: {
    fontSize: 11,
    color: "#B8A090",
    letterSpacing: "0.05em",
  },
  heroSub: {
    fontSize: 15,
    color: "#7A6555",
    marginBottom: 16,
  },
  heroQuote: {
    fontFamily: "'Playfair Display', serif",
    fontStyle: "italic",
    fontSize: 17,
    color: "#C17B74",
    lineHeight: 1.5,
    background: "#FFF0EC",
    padding: "14px 20px",
    borderRadius: 12,
    margin: "0 auto 16px",
  },
  progressPill: {
    display: "inline-block",
    background: "#7B9E87",
    color: "#fff",
    fontSize: 13,
    fontWeight: 500,
    padding: "6px 16px",
    borderRadius: 20,
  },
  sectionLabel: {
    fontSize: 13,
    fontWeight: 500,
    color: "#B8A090",
    letterSpacing: "0.08em",
    textTransform: "uppercase",
    marginBottom: 14,
  },
  cardGrid: {
    display: "flex",
    flexDirection: "column",
    gap: 12,
  },
  systemCard: {
    borderRadius: 14,
    padding: "18px 20px",
    position: "relative",
  },
  cardTop: {
    display: "flex",
    justifyContent: "space-between",
    alignItems: "center",
    marginBottom: 4,
  },
  cardEmoji: {
    fontSize: 26,
  },
  doneBadge: {
    color: "#fff",
    fontSize: 11,
    fontWeight: 600,
    padding: "3px 10px",
    borderRadius: 10,
  },
  cardTitle: {
    fontFamily: "'Playfair Display', serif",
    fontSize: 19,
    fontWeight: 700,
    marginBottom: 2,
  },
  cardSub: {
    fontSize: 13,
    color: "#7A6555",
  },
  cardAction: {
    fontSize: 12,
    color: "#B8A090",
    marginTop: 8,
  },
  footer: {
    textAlign: "center",
    marginTop: 40,
    paddingTop: 24,
    borderTop: "1px solid #EDE0D4",
  },
  footerText: {
    fontSize: 13,
    color: "#B8A090",
    marginBottom: 4,
  },
  footerLink: {
    fontSize: 12,
    color: "#C17B74",
    textDecoration: "none",
  },
  overlay: {
    position: "fixed",
    inset: 0,
    background: "rgba(61,46,34,0.5)",
    display: "flex",
    alignItems: "flex-end",
    justifyContent: "center",
    zIndex: 100,
    padding: 20,
  },
  modal: {
    background: "#fff",
    borderRadius: "20px 20px 0 0",
    padding: 24,
    maxWidth: 480,
    width: "100%",
    maxHeight: "80vh",
    overflowY: "auto",
  },
  modalHeader: {
    display: "flex",
    justifyContent: "space-between",
    alignItems: "center",
    fontFamily: "'Playfair Display', serif",
    fontSize: 18,
    fontWeight: 700,
    color: "#3D2E22",
    marginBottom: 16,
  },
  closeBtn: {
    background: "none",
    border: "none",
    fontSize: 18,
    color: "#B8A090",
    cursor: "pointer",
  },
  system_text_style: {
    fontSize: 14,
    lineHeight: 1.75,
    color: "#3D2E22",
    whiteSpace: "pre-wrap",
  },
  savedDate: {
    fontSize: 11,
    color: "#B8A090",
    marginTop: 12,
    marginBottom: 16,
  },
  rebuildBtn: {
    background: "#E8956D",
    color: "#fff",
    border: "none",
    borderRadius: 10,
    padding: "12px 20px",
    fontSize: 14,
    fontWeight: 500,
    width: "100%",
    cursor: "pointer",
  },
  backBtn: {
    background: "none",
    border: "none",
    fontSize: 14,
    color: "#B8A090",
    cursor: "pointer",
    marginBottom: 20,
    padding: 0,
  },
  builderHeader: {
    textAlign: "center",
    padding: "20px 16px",
    borderRadius: 14,
    marginBottom: 20,
  },
  builderEmoji: {
    fontSize: 36,
    display: "block",
    marginBottom: 6,
  },
  builderTitle: {
    fontFamily: "'Playfair Display', serif",
    fontSize: 24,
    fontWeight: 700,
    marginBottom: 4,
  },
  builderSub: {
    fontSize: 14,
    color: "#7A6555",
  },
  progressBar: {
    background: "#EDE0D4",
    borderRadius: 4,
    height: 6,
    marginBottom: 6,
    overflow: "hidden",
  },
  progressFill: {
    height: "100%",
    borderRadius: 4,
    transition: "width 0.4s ease",
  },
  progressText: {
    fontSize: 11,
    color: "#B8A090",
    marginBottom: 24,
    textAlign: "right",
  },
  questionCard: {
    background: "#fff",
    borderRadius: 16,
    padding: 22,
    boxShadow: "0 2px 16px rgba(0,0,0,0.06)",
  },
  questionText: {
    fontFamily: "'Playfair Display', serif",
    fontSize: 18,
    lineHeight: 1.5,
    color: "#3D2E22",
    marginBottom: 16,
  },
  textarea: {
    width: "100%",
    border: "1.5px solid #EDE0D4",
    borderRadius: 10,
    padding: "12px 14px",
    fontSize: 14,
    fontFamily: "'DM Sans', sans-serif",
    color: "#3D2E22",
    background: "#FBF7F2",
    resize: "none",
    marginBottom: 16,
  },
  nextBtn: {
    width: "100%",
    border: "none",
    borderRadius: 10,
    padding: "14px",
    fontSize: 15,
    fontWeight: 600,
    color: "#fff",
    transition: "all 0.2s",
  },
  prevAnswers: {
    marginTop: 24,
    padding: "16px",
    background: "#fff",
    borderRadius: 12,
    border: "1px solid #EDE0D4",
  },
  prevLabel: {
    fontSize: 11,
    color: "#B8A090",
    textTransform: "uppercase",
    letterSpacing: "0.07em",
    marginBottom: 10,
  },
  prevItem: {
    marginBottom: 10,
  },
  prevQ: {
    display: "block",
    fontSize: 12,
    color: "#B8A090",
    marginBottom: 2,
  },
  prevA: {
    display: "block",
    fontSize: 13,
    color: "#3D2E22",
  },
  loadingState: {
    textAlign: "center",
    paddingTop: 80,
  },
  loadingEmoji: {
    fontSize: 56,
    marginBottom: 20,
    display: "block",
  },
  loadingText: {
    fontFamily: "'Playfair Display', serif",
    fontSize: 22,
    color: "#C17B74",
    marginBottom: 8,
  },
  loadingSubtext: {
    fontSize: 14,
    color: "#B8A090",
  },
  resultHeader: {
    textAlign: "center",
    padding: "20px",
    borderRadius: 14,
    marginBottom: 20,
  },
  resultEmoji: {
    fontSize: 40,
    display: "block",
    marginBottom: 8,
  },
  resultTitle: {
    fontFamily: "'Playfair Display', serif",
    fontSize: 24,
    fontWeight: 700,
    marginBottom: 4,
  },
  resultSub: {
    fontSize: 14,
    color: "#7A6555",
  },
  systemBox: {
    background: "#fff",
    borderRadius: 16,
    padding: "20px 22px",
    fontSize: 14,
    lineHeight: 1.8,
    color: "#3D2E22",
    boxShadow: "0 2px 16px rgba(0,0,0,0.06)",
    marginBottom: 20,
    whiteSpace: "pre-wrap",
  },
  resultActions: {
    display: "flex",
    gap: 12,
    marginBottom: 28,
  },
  actionBtn: {
    flex: 1,
    border: "none",
    borderRadius: 10,
    padding: "13px",
    fontSize: 13,
    fontWeight: 600,
    color: "#fff",
    cursor: "pointer",
  },
  actionBtnOutline: {
    flex: 1,
    background: "transparent",
    border: "2px solid",
    borderRadius: 10,
    padding: "13px",
    fontSize: 13,
    fontWeight: 600,
    cursor: "pointer",
  },
  upsellBox: {
    background: "linear-gradient(135deg, #C17B74, #A67FA8)",
    borderRadius: 16,
    padding: "22px 20px",
    textAlign: "center",
    color: "#fff",
  },
  upsellTitle: {
    fontFamily: "'Playfair Display', serif",
    fontSize: 18,
    fontWeight: 700,
    marginBottom: 8,
  },
  upsellText: {
    fontSize: 13,
    lineHeight: 1.6,
    opacity: 0.9,
    marginBottom: 16,
  },
  upsellBtn: {
    display: "inline-block",
    background: "#fff",
    color: "#C17B74",
    fontWeight: 700,
    fontSize: 14,
    padding: "12px 24px",
    borderRadius: 10,
    textDecoration: "none",
  },
};
