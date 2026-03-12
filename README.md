import { useState, useEffect, useRef } from "react";

const USERNAME = "developerkunalonline";
const GH = "https://api.github.com";

const LANG_COLORS = {
  JavaScript: "#f1e05a", TypeScript: "#3178c6", Python: "#3572A5",
  Solidity: "#AA6746", "Jupyter Notebook": "#DA5B0B", HTML: "#e34c26",
  CSS: "#563d7c", Shell: "#89e051", Rust: "#dea584", Go: "#00ADD8",
  Java: "#b07219", PHP: "#4F5D95", Vue: "#41b883", React: "#61dafb",
  Ruby: "#701516", C: "#555555", "C++": "#f34b7d", "C#": "#178600",
};

function Cursor() {
  const [v, setV] = useState(true);
  useEffect(() => { const t = setInterval(() => setV(x => !x), 530); return () => clearInterval(t); }, []);
  return <span style={{ opacity: v ? 1 : 0, color: "#00ff88" }}>█</span>;
}

function TypeWriter({ text, speed = 40, onDone }) {
  const [displayed, setDisplayed] = useState("");
  useEffect(() => {
    setDisplayed("");
    let i = 0;
    const t = setInterval(() => {
      i++;
      setDisplayed(text.slice(0, i));
      if (i >= text.length) { clearInterval(t); onDone?.(); }
    }, speed);
    return () => clearInterval(t);
  }, [text]);
  return <span>{displayed}</span>;
}

function StatCard({ label, value, icon, delay = 0 }) {
  const [visible, setVisible] = useState(false);
  useEffect(() => { const t = setTimeout(() => setVisible(true), delay); return () => clearTimeout(t); }, [delay]);
  return (
    <div style={{
      border: "1px solid #00ff8840", background: "#0a0f0a",
      borderRadius: 2, padding: "16px 20px", transition: "all 0.5s",
      opacity: visible ? 1 : 0, transform: visible ? "translateY(0)" : "translateY(12px)",
      boxShadow: visible ? "0 0 20px #00ff8815" : "none",
    }}>
      <div style={{ fontSize: 22, marginBottom: 4 }}>{icon}</div>
      <div style={{ fontFamily: "'Courier New', monospace", fontSize: 28, fontWeight: 700, color: "#00ff88", letterSpacing: -1 }}>{value ?? "—"}</div>
      <div style={{ fontFamily: "'Courier New', monospace", fontSize: 11, color: "#4a7a5a", textTransform: "uppercase", letterSpacing: 2, marginTop: 4 }}>{label}</div>
    </div>
  );
}

function RepoCard({ repo, idx }) {
  const [hover, setHover] = useState(false);
  const [visible, setVisible] = useState(false);
  useEffect(() => { const t = setTimeout(() => setVisible(true), 200 + idx * 80); return () => clearTimeout(t); }, [idx]);
  const lang = repo.language || "Unknown";
  const color = LANG_COLORS[lang] || "#888";
  return (
    <a href={repo.html_url} target="_blank" rel="noreferrer" style={{ textDecoration: "none" }}>
      <div
        onMouseEnter={() => setHover(true)} onMouseLeave={() => setHover(false)}
        style={{
          border: `1px solid ${hover ? "#00ff88" : "#00ff8830"}`, background: hover ? "#0d150d" : "#080d08",
          borderRadius: 2, padding: "14px 16px", transition: "all 0.2s", cursor: "pointer",
          opacity: visible ? 1 : 0, transform: visible ? "translateX(0)" : "translateX(-10px)",
          boxShadow: hover ? "0 0 15px #00ff8820" : "none",
        }}
      >
        <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start", gap: 8 }}>
          <div style={{ fontFamily: "'Courier New', monospace", fontSize: 13, color: "#00ff88", fontWeight: 700 }}>
            {repo.fork ? "⑂ " : ""}{repo.name}
          </div>
          <div style={{ display: "flex", gap: 10, flexShrink: 0 }}>
            {repo.stargazers_count > 0 && <span style={{ fontFamily: "monospace", fontSize: 11, color: "#f1c232" }}>★ {repo.stargazers_count}</span>}
            {repo.forks_count > 0 && <span style={{ fontFamily: "monospace", fontSize: 11, color: "#8ab4f8" }}>⑂ {repo.forks_count}</span>}
          </div>
        </div>
        {repo.description && (
          <div style={{ fontFamily: "'Courier New', monospace", fontSize: 11, color: "#5a8a6a", marginTop: 6, lineHeight: 1.5 }}>{repo.description}</div>
        )}
        <div style={{ display: "flex", alignItems: "center", gap: 6, marginTop: 10 }}>
          <span style={{ width: 8, height: 8, borderRadius: "50%", background: color, flexShrink: 0 }} />
          <span style={{ fontFamily: "monospace", fontSize: 10, color: "#4a6a5a" }}>{lang}</span>
          {repo.updated_at && (
            <span style={{ fontFamily: "monospace", fontSize: 10, color: "#3a5a4a", marginLeft: "auto" }}>
              {new Date(repo.updated_at).toLocaleDateString("en-IN", { month: "short", year: "numeric" })}
            </span>
          )}
        </div>
      </div>
    </a>
  );
}

function LangBar({ langs }) {
  const total = Object.values(langs).reduce((a, b) => a + b, 0);
  const sorted = Object.entries(langs).sort((a, b) => b[1] - a[1]).slice(0, 6);
  return (
    <div>
      <div style={{ display: "flex", height: 8, borderRadius: 4, overflow: "hidden", marginBottom: 14, gap: 1 }}>
        {sorted.map(([lang, bytes]) => (
          <div key={lang} title={lang} style={{
            width: `${(bytes / total * 100).toFixed(1)}%`,
            background: LANG_COLORS[lang] || "#888",
            transition: "width 1s ease"
          }} />
        ))}
      </div>
      <div style={{ display: "flex", flexWrap: "wrap", gap: "8px 16px" }}>
        {sorted.map(([lang, bytes]) => (
          <div key={lang} style={{ display: "flex", alignItems: "center", gap: 5 }}>
            <span style={{ width: 8, height: 8, borderRadius: "50%", background: LANG_COLORS[lang] || "#888" }} />
            <span style={{ fontFamily: "monospace", fontSize: 11, color: "#6a9a7a" }}>{lang}</span>
            <span style={{ fontFamily: "monospace", fontSize: 10, color: "#3a5a4a" }}>{(bytes / total * 100).toFixed(1)}%</span>
          </div>
        ))}
      </div>
    </div>
  );
}

export default function App() {
  const [user, setUser] = useState(null);
  const [repos, setRepos] = useState([]);
  const [langs, setLangs] = useState({});
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  const [phase, setPhase] = useState(0); // 0=booting, 1=fetching, 2=done
  const [tab, setTab] = useState("repos");
  const [filter, setFilter] = useState("");

  useEffect(() => {
    const t = setTimeout(() => setPhase(1), 1200);
    return () => clearTimeout(t);
  }, []);

  useEffect(() => {
    if (phase !== 1) return;
    async function load() {
      try {
        const [uRes, rRes] = await Promise.all([
          fetch(`${GH}/users/${USERNAME}`),
          fetch(`${GH}/users/${USERNAME}/repos?per_page=100&sort=updated`),
        ]);
        if (!uRes.ok) throw new Error("User not found");
        const userData = await uRes.json();
        const repoData = await rRes.json();
        setUser(userData);
        setRepos(repoData);

        const langMap = {};
        await Promise.all(
          repoData.filter(r => !r.fork && r.language).slice(0, 30).map(async (repo) => {
            try {
              const res = await fetch(repo.languages_url);
              const data = await res.json();
              Object.entries(data).forEach(([l, b]) => { langMap[l] = (langMap[l] || 0) + b; });
            } catch {}
          })
        );
        setLangs(langMap);
        setPhase(2);
      } catch (e) {
        setError(e.message);
      } finally {
        setLoading(false);
      }
    }
    load();
  }, [phase]);

  const totalStars = repos.reduce((a, r) => a + r.stargazers_count, 0);
  const ownRepos = repos.filter(r => !r.fork);
  const forkedRepos = repos.filter(r => r.fork);
  const filteredRepos = (tab === "repos" ? ownRepos : tab === "forks" ? forkedRepos : repos)
    .filter(r => r.name.toLowerCase().includes(filter.toLowerCase()) || (r.description || "").toLowerCase().includes(filter.toLowerCase()));

  const lines = [
    `> Initializing github.profile v2.5...`,
    `> Connecting to api.github.com`,
    `> Fetching user: ${USERNAME}`,
  ];

  return (
    <div style={{
      minHeight: "100vh", background: "#050905",
      backgroundImage: "radial-gradient(ellipse at 20% 20%, #0a1a0a 0%, transparent 50%), radial-gradient(ellipse at 80% 80%, #081208 0%, transparent 50%)",
      fontFamily: "'Courier New', monospace", color: "#c8e6c9", padding: "24px 20px",
    }}>
      {/* Scanline overlay */}
      <div style={{
        position: "fixed", inset: 0, pointerEvents: "none", zIndex: 1000,
        backgroundImage: "repeating-linear-gradient(0deg, transparent, transparent 2px, rgba(0,0,0,0.03) 2px, rgba(0,0,0,0.03) 4px)",
      }} />

      {/* Header */}
      <div style={{ maxWidth: 900, margin: "0 auto" }}>
        <div style={{ borderBottom: "1px solid #00ff8820", paddingBottom: 16, marginBottom: 24 }}>
          <div style={{ fontSize: 10, color: "#2a4a3a", letterSpacing: 3, marginBottom: 8, textTransform: "uppercase" }}>
            GITHUB.PROFILE / DASHBOARD / {new Date().toLocaleDateString("en-IN")}
          </div>
          <div style={{ fontSize: 22, color: "#00ff88", fontWeight: 700, letterSpacing: 1 }}>
            {phase < 2 ? (
              <span>
                <TypeWriter text={lines[Math.min(phase, lines.length - 1)]} speed={35} />
                <Cursor />
              </span>
            ) : (
              <span>~ {user?.name || USERNAME} <Cursor /></span>
            )}
          </div>
        </div>

        {phase < 2 && (
          <div style={{ textAlign: "center", padding: "60px 0", color: "#2a5a3a" }}>
            <div style={{ fontSize: 48, marginBottom: 16 }}>⬡</div>
            <div style={{ fontSize: 12, letterSpacing: 2 }}>LOADING PROFILE DATA...</div>
            {[...Array(3)].map((_, i) => (
              <div key={i} style={{ marginTop: 8, fontSize: 11, color: "#1a3a2a", animationDelay: `${i * 0.3}s` }}>
                {lines[i]}
              </div>
            ))}
          </div>
        )}

        {error && (
          <div style={{ color: "#ff4444", fontSize: 13, padding: 20, border: "1px solid #ff444430", borderRadius: 2 }}>
            ✕ ERROR: {error}
          </div>
        )}

        {phase === 2 && user && (
          <>
            {/* Profile row */}
            <div style={{ display: "flex", gap: 24, marginBottom: 32, alignItems: "flex-start", flexWrap: "wrap" }}>
              <div style={{ position: "relative", flexShrink: 0 }}>
                <img src={user.avatar_url} alt="avatar" style={{
                  width: 80, height: 80, borderRadius: 2,
                  border: "2px solid #00ff8840", filter: "grayscale(20%)",
                }} />
                <div style={{ position: "absolute", inset: -4, border: "1px solid #00ff8820", borderRadius: 4, pointerEvents: "none" }} />
              </div>
              <div style={{ flex: 1, minWidth: 200 }}>
                <div style={{ fontSize: 20, color: "#00ff88", fontWeight: 700, marginBottom: 2 }}>{user.name}</div>
                <div style={{ fontSize: 12, color: "#3a6a4a", marginBottom: 8 }}>@{user.login}</div>
                {user.bio && <div style={{ fontSize: 12, color: "#7aaa8a", lineHeight: 1.6, marginBottom: 8, maxWidth: 480 }}>{user.bio}</div>}
                <div style={{ display: "flex", gap: 16, flexWrap: "wrap" }}>
                  {user.location && <span style={{ fontSize: 11, color: "#3a5a4a" }}>📍 {user.location}</span>}
                  {user.company && <span style={{ fontSize: 11, color: "#3a5a4a" }}>🏢 {user.company}</span>}
                  {user.blog && <a href={user.blog} target="_blank" rel="noreferrer" style={{ fontSize: 11, color: "#00cc66", textDecoration: "none" }}>🔗 {user.blog}</a>}
                  {user.twitter_username && <a href={`https://twitter.com/${user.twitter_username}`} target="_blank" rel="noreferrer" style={{ fontSize: 11, color: "#00cc66", textDecoration: "none" }}>🐦 @{user.twitter_username}</a>}
                </div>
                <div style={{ marginTop: 8, fontSize: 11, color: "#2a4a3a" }}>
                  MEMBER SINCE {new Date(user.created_at).getFullYear()} · LAST ACTIVE {new Date(user.updated_at).toLocaleDateString("en-IN")}
                </div>
              </div>
              <a href={user.html_url} target="_blank" rel="noreferrer" style={{
                padding: "8px 16px", border: "1px solid #00ff8850", color: "#00ff88",
                fontSize: 11, textDecoration: "none", letterSpacing: 1, borderRadius: 2,
                background: "#0a150a", alignSelf: "flex-start",
                transition: "all 0.2s",
              }}>↗ VIEW ON GITHUB</a>
            </div>

            {/* Stats grid */}
            <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(150px, 1fr))", gap: 12, marginBottom: 32 }}>
              <StatCard icon="📦" label="Repositories" value={user.public_repos} delay={0} />
              <StatCard icon="★" label="Total Stars" value={totalStars} delay={100} />
              <StatCard icon="👥" label="Followers" value={user.followers} delay={200} />
              <StatCard icon="👤" label="Following" value={user.following} delay={300} />
              <StatCard icon="🍴" label="Forks Made" value={forkedRepos.length} delay={400} />
              <StatCard icon="💻" label="Own Repos" value={ownRepos.length} delay={500} />
            </div>

            {/* Languages */}
            {Object.keys(langs).length > 0 && (
              <div style={{ border: "1px solid #00ff8825", borderRadius: 2, padding: 20, marginBottom: 24, background: "#080d08" }}>
                <div style={{ fontSize: 10, color: "#3a5a4a", letterSpacing: 3, textTransform: "uppercase", marginBottom: 16 }}>
                  ▸ LANGUAGE DISTRIBUTION
                </div>
                <LangBar langs={langs} />
              </div>
            )}

            {/* Repos */}
            <div style={{ border: "1px solid #00ff8825", borderRadius: 2, padding: 20, background: "#080d08" }}>
              <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 16, flexWrap: "wrap", gap: 10 }}>
                <div style={{ fontSize: 10, color: "#3a5a4a", letterSpacing: 3, textTransform: "uppercase" }}>
                  ▸ REPOSITORIES
                </div>
                <div style={{ display: "flex", gap: 8, alignItems: "center", flexWrap: "wrap" }}>
                  {["repos", "forks", "all"].map(t => (
                    <button key={t} onClick={() => setTab(t)} style={{
                      fontFamily: "monospace", fontSize: 10, padding: "4px 10px", cursor: "pointer",
                      border: `1px solid ${tab === t ? "#00ff88" : "#2a4a3a"}`,
                      background: tab === t ? "#00ff8810" : "transparent",
                      color: tab === t ? "#00ff88" : "#3a5a4a",
                      borderRadius: 2, letterSpacing: 1,
                    }}>
                      {t.toUpperCase()}
                    </button>
                  ))}
                  <input
                    value={filter} onChange={e => setFilter(e.target.value)}
                    placeholder="filter..." style={{
                      fontFamily: "monospace", fontSize: 11, padding: "4px 10px",
                      background: "#050905", border: "1px solid #1a3a2a",
                      color: "#8aaa9a", borderRadius: 2, outline: "none", width: 120,
                    }}
                  />
                </div>
              </div>
              <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(280px, 1fr))", gap: 10 }}>
                {filteredRepos.length === 0
                  ? <div style={{ color: "#3a5a4a", fontSize: 12, padding: 20, gridColumn: "1/-1", textAlign: "center" }}>No repositories found.</div>
                  : filteredRepos.map((repo, i) => <RepoCard key={repo.id} repo={repo} idx={i} />)
                }
              </div>
            </div>

            {/* Footer */}
            <div style={{ marginTop: 24, textAlign: "center", fontSize: 10, color: "#1a3a2a", letterSpacing: 2 }}>
              LIVE DATA · github.com/{USERNAME} · {new Date().toLocaleString("en-IN")}
            </div>
          </>
        )}
      </div>
    </div>
  );
}
