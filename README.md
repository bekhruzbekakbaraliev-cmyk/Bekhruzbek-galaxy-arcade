/* ===== src/components/game/engine.js ===== */
const COLORS = {
  ship: "#22d3ee",
  bullet: "#d9fdff",
  rock: "#a78bfa",
  drone: "#f472b6",
  heavy: "#fbbf24",
  shield: "#38bdf8",
  rapid: "#fbbf24",
  spread: "#e879f9",
};

const rand = (min, max) => min + Math.random() * (max - min);
const clamp = (value, min, max) => Math.max(min, Math.min(max, value));

export class ArcadeEngine {
  constructor(canvas, handlers = {}) {
    this.canvas = canvas;
    this.ctx = canvas.getContext("2d");
    this.onStats = handlers.onStats || (() => {});
    this.onGameOver = handlers.onGameOver || (() => {});

    this.running = false;
    this.paused = false;
    this.raf = null;
    this.lastTime = 0;
    this.keys = new Set();
    this.targetX = null;
    this.width = 0;
    this.height = 0;
    this.dpr = 1;

    this.reset();
    this.bind();
    this.resize();
    this.draw();
  }

  bind() {
    this.handlePointer = (event) => {
      const rect = this.canvas.getBoundingClientRect();
      this.targetX = event.clientX - rect.left;
    };
    this.handleKeyDown = (event) => {
      const key = event.key.toLowerCase();
      if (["arrowleft", "arrowright", "a", "d"].includes(key)) {
        this.keys.add(key);
        if (this.running && !this.paused) event.preventDefault();
      }
    };
    this.handleKeyUp = (event) => {
      this.keys.delete(event.key.toLowerCase());
    };

    this.canvas.addEventListener("pointermove", this.handlePointer);
    this.canvas.addEventListener("pointerdown", this.handlePointer);
    window.addEventListener("keydown", this.handleKeyDown);
    window.addEventListener("keyup", this.handleKeyUp);

    this.observer = new ResizeObserver(() => {
      this.resize();
      if (!this.running) this.draw();
    });
    this.observer.observe(this.canvas);
  }

  destroy() {
    this.running = false;
    cancelAnimationFrame(this.raf);
    this.observer?.disconnect();
    this.canvas.removeEventListener("pointermove", this.handlePointer);
    this.canvas.removeEventListener("pointerdown", this.handlePointer);
    window.removeEventListener("keydown", this.handleKeyDown);
    window.removeEventListener("keyup", this.handleKeyUp);
  }

  resize() {
    const rect = this.canvas.getBoundingClientRect();
    if (!rect.width || !rect.height) return;
    this.dpr = Math.min(window.devicePixelRatio || 1, 2);
    this.width = rect.width;
    this.height = rect.height;
    this.canvas.width = Math.round(this.width * this.dpr);
    this.canvas.height = Math.round(this.height * this.dpr);
    this.ctx.setTransform(this.dpr, 0, 0, this.dpr, 0, 0);

    if (this.player) {
      this.player.y = this.height - 64;
      this.player.x = clamp(this.player.x, this.player.r + 8, this.width - this.player.r - 8);
    }
  }

  reset() {
    const w = this.width || 800;
    const h = this.height || 600;

    this.player = {
      x: w / 2,
      y: h - 64,
      r: 15,
      invuln: 0,
      shield: false,
      rapid: 0,
      spread: 0,
      cooldown: 0,
    };
    this.bullets = [];
    this.enemies = [];
    this.powerups = [];
    this.particles = [];
    this.stars = Array.from({ length: 90 }, () => ({
      x: Math.random() * w,
      y: Math.random() * h,
      z: rand(0.3, 1),
      s: rand(0.7, 1.9),
    }));

    this.score = 0;
    this.wave = 1;
    this.lives = 3;
    this.kills = 0;
    this.killsInWave = 0;
    this.killsToNext = 8;
    this.combo = 0;
    this.comboTimer = 0;
    this.bestCombo = 0;
    this.spawnTimer = 0.8;
    this.statsTimer = 0;
    this.elapsed = 0;
    this.flash = 0;
    this.banner = null;
    this.targetX = null;
    this.keys.clear();
  }

  start() {
    this.reset();
    this.resize();
    this.running = true;
    this.paused = false;
    this.lastTime = 0;
    cancelAnimationFrame(this.raf);
    this.emitStats();
    this.raf = requestAnimationFrame((timestamp) => this.loop(timestamp));
  }

  pause() {
    this.paused = true;
  }

  resume() {
    this.paused = false;
  }

  loop(timestamp) {
    if (!this.running) return;
    if (this.lastTime === 0) this.lastTime = timestamp;
    const dt = Math.min(0.04, (timestamp - this.lastTime) / 1000);
    this.lastTime = timestamp;
    if (!this.paused) this.update(dt);
    this.draw();
    this.raf = requestAnimationFrame((next) => this.loop(next));
  }

  multiplier() {
    return 1 + Math.min(4, Math.floor(this.combo / 4));
  }

  update(dt) {
    this.elapsed += dt;
    const p = this.player;
    const w = this.width;
    const h = this.height;

    for (const star of this.stars) {
      star.y += star.z * 46 * dt;
      if (star.y > h + 4) {
        star.y = -4;
        star.x = Math.random() * w;
      }
    }

    let dir = 0;
    if (this.keys.has("arrowleft") || this.keys.has("a")) dir -= 1;
    if (this.keys.has("arrowright") || this.keys.has("d")) dir += 1;
    if (dir !== 0) {
      this.targetX = null;
      p.x += dir * 480 * dt;
    } else if (this.targetX !== null) {
      p.x += (this.targetX - p.x) * Math.min(1, dt * 18);
    }
    p.x = clamp(p.x, p.r + 8, w - p.r - 8);
    p.y = h - 64;

    if (p.invuln > 0) p.invuln -= dt;
    if (p.rapid > 0) p.rapid -= dt;
    if (p.spread > 0) p.spread -= dt;

    p.cooldown -= dt;
    if (p.cooldown <= 0) {
      p.cooldown = p.rapid > 0 ? 0.08 : 0.15;
      this.fire();
    }

    if (this.comboTimer > 0) {
      this.comboTimer -= dt;
      if (this.comboTimer <= 0) this.combo = 0;
    }

    this.spawnTimer -= dt;
    if (this.spawnTimer <= 0) {
      this.spawnEnemy();
      this.spawnTimer = Math.max(0.34, 1.1 - this.wave * 0.055) * rand(0.75, 1.25);
    }

    for (const bullet of this.bullets) {
      bullet.x += bullet.vx * dt;
      bullet.y += bullet.vy * dt;
    }
    this.bullets = this.bullets.filter(
      (b) => b.y > -20 && b.x > -20 && b.x < w + 20 && !b.dead,
    );

    for (const enemy of this.enemies) {
      enemy.y += enemy.vy * dt;
      if (enemy.kind === "drone") enemy.x += Math.sin(this.elapsed * 3 + enemy.seed) * 70 * dt;
      enemy.x = clamp(enemy.x, enemy.r, w - enemy.r);
    }

    for (const enemy of this.enemies) {
      for (const bullet of this.bullets) {
        if (bullet.dead) continue;
        const dx = bullet.x - enemy.x;
        const dy = bullet.y - enemy.y;
        if (dx * dx + dy * dy < (enemy.r + 5) * (enemy.r + 5)) {
          bullet.dead = true;
          enemy.hp -= 1;
          this.burst(bullet.x, bullet.y, COLORS.bullet, 3, 90);
          if (enemy.hp <= 0) this.destroyEnemy(enemy);
          break;
        }
      }
    }
    this.bullets = this.bullets.filter((b) => !b.dead);
    this.enemies = this.enemies.filter((e) => e.hp > 0 && e.y - e.r < h + 40);

    for (const enemy of this.enemies) {
      const dx = enemy.x - p.x;
      const dy = enemy.y - p.y;
      if (dx * dx + dy * dy < (enemy.r + p.r) * (enemy.r + p.r)) {
        this.burst(enemy.x, enemy.y, enemy.color, 12, 200);
        enemy.hp = 0;
        this.hitPlayer();
      }
    }
    this.enemies = this.enemies.filter((e) => e.hp > 0);

    for (const powerup of this.powerups) {
      powerup.y += powerup.vy * dt;
      powerup.spin += dt * 2.4;
      const dx = powerup.x - p.x;
      const dy = powerup.y - p.y;
      if (dx * dx + dy * dy < (powerup.r + p.r + 6) ** 2) {
        powerup.collected = true;
        if (powerup.type === "shield") p.shield = true;
        if (powerup.type === "rapid") p.rapid = 9;
        if (powerup.type === "spread") p.spread = 11;
        this.burst(powerup.x, powerup.y, COLORS[powerup.type], 10, 160);
      }
    }
    this.powerups = this.powerups.filter((pu) => !pu.collected && pu.y < h + 30);

    for (const particle of this.particles) {
      particle.x += particle.vx * dt;
      particle.y += particle.vy * dt;
      particle.vx *= 0.97;
      particle.vy *= 0.97;
      particle.life -= dt;
    }
    this.particles = this.particles.filter((particle) => particle.life > 0);

    if (this.banner) {
      this.banner.time -= dt;
      if (this.banner.time <= 0) this.banner = null;
    }
    if (this.flash > 0) this.flash = Math.max(0, this.flash - dt * 2.2);

    this.statsTimer -= dt;
    if (this.statsTimer <= 0) {
      this.statsTimer = 0.1;
      this.emitStats();
    }
  }

  fire() {
    const p = this.player;
    const angles = p.spread > 0 ? [-0.24, 0, 0.24] : [0];
    for (const angle of angles) {
      this.bullets.push({
        x: p.x,
        y: p.y - 16,
        vx: Math.sin(angle) * 620,
        vy: -Math.cos(angle) * 620,
      });
    }
  }

  spawnEnemy() {
    const roll = Math.random();
    let kind = "rock";
    if (this.wave >= 2 && roll > 0.62) kind = "drone";
    if (this.wave >= 4 && roll > 0.9) kind = "heavy";

    const speed = 60 + this.wave * 12;
    const shapes = {
      rock: { r: 17, hp: 2, vy: speed, color: COLORS.rock },
      drone: { r: 12, hp: 1, vy: speed * 1.45, color: COLORS.drone },
      heavy: { r: 26, hp: 7, vy: speed * 0.72, color: COLORS.heavy },
    };
    const base = shapes[kind];

    this.enemies.push({
      kind,
      x: rand(base.r + 12, Math.max(base.r + 13, this.width - base.r - 12)),
      y: -base.r - 10,
      r: base.r,
      hp: base.hp,
      vy: base.vy * rand(0.9, 1.15),
      color: base.color,
      seed: rand(0, 10),
    });
  }

  destroyEnemy(enemy) {
    enemy.hp = 0;
    this.burst(enemy.x, enemy.y, enemy.color, 14, 230);
    this.score += 100 * this.multiplier();
    this.kills += 1;
    this.killsInWave += 1;
    this.combo += 1;
    this.comboTimer = 2.4;
    this.bestCombo = Math.max(this.bestCombo, this.combo);
    if (Math.random() < 0.12) this.dropPowerup(enemy.x, enemy.y);
    if (this.killsInWave >= this.killsToNext) this.nextWave();
  }

  dropPowerup(x, y) {
    const types = ["shield", "rapid", "spread"];
    this.powerups.push({
      x,
      y,
      vy: 90,
      r: 13,
      spin: rand(0, Math.PI),
      type: types[Math.floor(Math.random() * types.length)],
    });
  }

  hitPlayer() {
    const p = this.player;
    if (p.invuln > 0) return;

    if (p.shield) {
      p.shield = false;
      p.invuln = 1.1;
      this.flash = 0.35;
      this.burst(p.x, p.y, COLORS.shield, 16, 210);
      return;
    }

    this.lives -= 1;
    this.combo = 0;
    this.comboTimer = 0;
    this.flash = 0.8;
    this.burst(p.x, p.y, COLORS.ship, 22, 260);

    if (this.lives <= 0) {
      this.gameOver();
      return;
    }
    p.invuln = 2;
  }

  nextWave() {
    this.wave += 1;
    this.killsInWave = 0;
    this.killsToNext = 8 + this.wave * 2;
    this.banner = { text: `WAVE ${this.wave}`, time: 1.8 };
  }

  gameOver() {
    this.running = false;
    cancelAnimationFrame(this.raf);
    this.emitStats();
    this.onGameOver({
      score: this.score,
      wave: this.wave,
      kills: this.kills,
      bestCombo: this.bestCombo,
    });
  }

  burst(x, y, color, count, speed) {
    for (let i = 0; i < count; i += 1) {
      const angle = rand(0, Math.PI * 2);
      const velocity = rand(speed * 0.3, speed);
      const life = rand(0.25, 0.6);
      this.particles.push({
        x,
        y,
        vx: Math.cos(angle) * velocity,
        vy: Math.sin(angle) * velocity,
        life,
        max: life,
        color,
        size: rand(1.5, 3.2),
      });
    }
  }

  emitStats() {
    this.onStats({
      score: this.score,
      wave: this.wave,
      lives: Math.max(0, this.lives),
      combo: this.combo,
      multiplier: this.multiplier(),
      shield: this.player.shield,
      rapid: Math.max(0, this.player.rapid),
      spread: Math.max(0, this.player.spread),
      kills: this.kills,
    });
  }

  draw() {
    const ctx = this.ctx;
    const w = this.width;
    const h = this.height;
    if (!w || !h) return;

    ctx.clearRect(0, 0, w, h);
    const background = ctx.createLinearGradient(0, 0, 0, h);
    background.addColorStop(0, "#08060f");
    background.addColorStop(0.55, "#0a0819");
    background.addColorStop(1, "#140b28");
    ctx.fillStyle = background;
    ctx.fillRect(0, 0, w, h);

    for (const star of this.stars) {
      ctx.globalAlpha = 0.2 + star.z * 0.6;
      ctx.fillStyle = "#dff7ff";
      ctx.fillRect(star.x, star.y, star.s, star.s);
    }
    ctx.globalAlpha = 1;

    ctx.save();
    ctx.shadowColor = "rgba(34,211,238,0.9)";
    ctx.shadowBlur = 12;
    ctx.strokeStyle = COLORS.bullet;
    ctx.lineWidth = 3;
    ctx.lineCap = "round";
    ctx.beginPath();
    for (const bullet of this.bullets) {
      ctx.moveTo(bullet.x, bullet.y);
      ctx.lineTo(bullet.x - bullet.vx * 0.018, bullet.y - bullet.vy * 0.018);
    }
    ctx.stroke();
    ctx.restore();

    for (const enemy of this.enemies) {
      const sides = enemy.kind === "drone" ? 4 : enemy.kind === "heavy" ? 8 : 6;
      ctx.save();
      ctx.translate(enemy.x, enemy.y);
      ctx.shadowColor = enemy.color;
      ctx.shadowBlur = 14;
      ctx.strokeStyle = enemy.color;
      ctx.fillStyle = "rgba(10,8,24,0.85)";
      ctx.lineWidth = 2.2;
      ctx.beginPath();
      for (let i = 0; i < sides; i += 1) {
        const angle =
          (Math.PI * 2 * i) / sides -
          Math.PI / 2 +
          (enemy.kind === "drone" ? this.elapsed * 1.6 : 0);
        const px = Math.cos(angle) * enemy.r;
        const py = Math.sin(angle) * enemy.r;
        if (i === 0) ctx.moveTo(px, py);
        else ctx.lineTo(px, py);
      }
      ctx.closePath();
      ctx.fill();
      ctx.stroke();
      ctx.restore();
    }

    for (const powerup of this.powerups) {
      const color = COLORS[powerup.type];
      ctx.save();
      ctx.translate(powerup.x, powerup.y);
      ctx.rotate(powerup.spin);
      ctx.strokeStyle = color;
      ctx.shadowColor = color;
      ctx.shadowBlur = 14;
      ctx.lineWidth = 2;
      ctx.strokeRect(-powerup.r * 0.7, -powerup.r * 0.7, powerup.r * 1.4, powerup.r * 1.4);
      ctx.restore();

      ctx.save();
      ctx.fillStyle = color;
      ctx.font = "bold 10px 'JetBrains Mono', monospace";
      ctx.textAlign = "center";
      ctx.textBaseline = "middle";
      const label = powerup.type === "shield" ? "S" : powerup.type === "rapid" ? "R" : "W";
      ctx.fillText(label, powerup.x, powerup.y);
      ctx.restore();
    }

    const p = this.player;
    ctx.save();
    ctx.translate(p.x, p.y);
    if (p.invuln > 0 && Math.floor(this.elapsed * 12) % 2 === 0) ctx.globalAlpha = 0.35;
    ctx.shadowColor = "rgba(34,211,238,0.9)";
    ctx.shadowBlur = 18;
    ctx.fillStyle = COLORS.ship;
    ctx.beginPath();
    ctx.moveTo(0, -18);
    ctx.lineTo(12, 12);
    ctx.lineTo(0, 6);
    ctx.lineTo(-12, 12);
    ctx.closePath();
    ctx.fill();
    ctx.shadowBlur = 0;
    ctx.fillStyle = "#061018";
    ctx.beginPath();
    ctx.arc(0, -2, 3.2, 0, Math.PI * 2);
    ctx.fill();
    if (p.shield) {
      ctx.strokeStyle = "rgba(56,189,248,0.9)";
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.arc(0, 0, 24, 0, Math.PI * 2);
      ctx.stroke();
    }
    ctx.restore();

    for (const particle of this.particles) {
      ctx.globalAlpha = Math.max(0, particle.life / particle.max);
      ctx.fillStyle = particle.color;
      ctx.beginPath();
      ctx.arc(particle.x, particle.y, particle.size, 0, Math.PI * 2);
      ctx.fill();
    }
    ctx.globalAlpha = 1;

    if (this.banner) {
      ctx.save();
      ctx.globalAlpha = Math.min(1, this.banner.time * 1.6);
      ctx.fillStyle = "#e9fbff";
      ctx.font = "700 28px Orbitron, sans-serif";
      ctx.textAlign = "center";
      ctx.textBaseline = "middle";
      ctx.shadowColor = "rgba(34,211,238,0.8)";
      ctx.shadowBlur = 24;
      ctx.fillText(this.banner.text, w / 2, h * 0.32);
      ctx.restore();
    }

    if (this.flash > 0) {
      ctx.fillStyle = `rgba(255,255,255,${this.flash * 0.18})`;
      ctx.fillRect(0, 0, w, h);
    }
  }
}

/* ===== src/components/game/GameStage.jsx ===== */
import { useCallback, useEffect, useRef, useState } from "react";
import { ArcadeEngine } from "@/components/game/engine";
import GameHud from "@/components/game/GameHud";
import GameOverPanel from "@/components/game/GameOverPanel";
import PausedOverlay from "@/components/game/PausedOverlay";
import StartOverlay from "@/components/game/StartOverlay";

const INITIAL_STATS = {
  score: 0,
  wave: 1,
  lives: 3,
  combo: 0,
  multiplier: 1,
  shield: false,
  rapid: 0,
  spread: 0,
  kills: 0,
};

export default function GameStage() {
  const canvasRef = useRef(null);
  const engineRef = useRef(null);
  const [phase, setPhase] = useState("idle");
  const [stats, setStats] = useState(INITIAL_STATS);
  const [result, setResult] = useState(null);

  useEffect(() => {
    const engine = new ArcadeEngine(canvasRef.current, {
      onStats: (next) => setStats(next),
      onGameOver: (outcome) => {
        setResult(outcome);
        setPhase("over");
      },
    });
    engineRef.current = engine;
    return () => {
      engine.destroy();
      engineRef.current = null;
    };
  }, []);

  const start = useCallback(() => {
    setResult(null);
    setStats(INITIAL_STATS);
    setPhase("playing");
    engineRef.current?.start();
  }, []);

  const togglePause = useCallback(() => {
    if (phase === "playing") {
      engineRef.current?.pause();
      setPhase("paused");
    } else if (phase === "paused") {
      engineRef.current?.resume();
      setPhase("playing");
    }
  }, [phase]);

  useEffect(() => {
    const onKey = (event) => {
      if (event.key === "Escape" && (phase === "playing" || phase === "paused")) {
        event.preventDefault();
        togglePause();
      }
    };
    window.addEventListener("keydown", onKey);
    return () => window.removeEventListener("keydown", onKey);
  }, [phase, togglePause]);

  useEffect(() => {
    const onVisibility = () => {
      if (document.hidden && phase === "playing") {
        engineRef.current?.pause();
        setPhase("paused");
      }
    };
    document.addEventListener("visibilitychange", onVisibility);
    return () => document.removeEventListener("visibilitychange", onVisibility);
  }, [phase]);

  return (
    <div className="relative overflow-hidden rounded-2xl border border-border bg-card shadow-[0_40px_120px_-70px_hsl(var(--primary))]">
      <div className="relative aspect-[3/4] w-full sm:aspect-[4/3] lg:aspect-[16/10]">
        <canvas ref={canvasRef} className="absolute inset-0 h-full w-full touch-none" />
        {phase === "playing" && <GameHud stats={stats} onPause={togglePause} />}
        {phase === "idle" && <StartOverlay onStart={start} />}
        {phase === "paused" && <PausedOverlay onResume={togglePause} />}
        {phase === "over" && result && <GameOverPanel result={result} onReplay={start} />}
      </div>
    </div>
  );
}

/* ===== src/components/game/GameHud.jsx ===== */
import { Heart, Pause, Shield, Sparkles, Zap } from "lucide-react";
import { Button } from "@/components/ui/button";

export default function GameHud({ stats, onPause }) {
  return (
    <div className="pointer-events-none absolute inset-0 select-none p-3 sm:p-4">
      <div className="flex items-start justify-between gap-3">
        <div>
          <p className="text-[10px] font-semibold uppercase tracking-[0.22em] text-primary/80">
            Score
          </p>
          <p className="font-mono text-2xl font-bold leading-none text-foreground sm:text-3xl">
            {stats.score.toLocaleString("en-US")}
          </p>
          <div className="mt-2 flex items-center gap-1.5">
            <span className="rounded-full border border-border bg-background/60 px-2 py-0.5 text-[10px] font-semibold uppercase tracking-[0.14em] text-muted-foreground">
              Wave {stats.wave}
            </span>
            {stats.multiplier > 1 && (
              <span className="rounded-full bg-accent/20 px-2 py-0.5 text-[10px] font-bold text-accent">
                Ã—{stats.multiplier}
              </span>
            )}
          </div>
        </div>

        <div className="flex items-center gap-2">
          <div className="flex items-center gap-1">
            {[0, 1, 2].map((index) => (
              <Heart
                key={index}
                className={
                  index < stats.lives
                    ? "h-4 w-4 text-accent"
                    : "h-4 w-4 text-muted-foreground/30"
                }
                fill={index < stats.lives ? "currentColor" : "none"}
              />
            ))}
          </div>
          <Button
            type="button"
            size="icon"
            variant="secondary"
            className="pointer-events-auto h-8 w-8"
            onClick={onPause}
            aria-label="Pause game"
          >
            <Pause className="h-4 w-4" />
          </Button>
        </div>
      </div>

      {(stats.shield || stats.rapid > 0 || stats.spread > 0) && (
        <div className="absolute bottom-3 left-3 flex flex-wrap gap-2">
          {stats.shield && <Chip icon={Shield} label="Shield" />}
          {stats.rapid > 0 && <Chip icon={Zap} label={`Rapid ${Math.ceil(stats.rapid)}s`} />}
          {stats.spread > 0 && <Chip icon={Sparkles} label={`Spread ${Math.ceil(stats.spread)}s`} />}
        </div>
      )}
    </div>
  );
}

function Chip({ icon: Icon, label }) {
  return (
    <span className="inline-flex items-center gap-1.5 rounded-full border border-border bg-background/70 px-2.5 py-1 text-[10px] font-semibold uppercase tracking-[0.12em] text-foreground backdrop-blur-sm">
      <Icon className="h-3 w-3 text-primary" />
      {label}
    </span>
  );
}

/* ===== src/components/game/StartOverlay.jsx ===== */
import { Crosshair, MoveHorizontal, Play } from "lucide-react";
import { Button } from "@/components/ui/button";

export default function StartOverlay({ onStart }) {
  return (
    <div className="absolute inset-0 z-20 flex flex-col items-center justify-center gap-6 bg-background/70 p-6 text-center backdrop-blur-sm">
      <div>
        <p className="text-[10px] font-semibold uppercase tracking-[0.3em] text-primary">
          Arcade Galaxy
        </p>
        <h2 className="mt-2 font-display text-2xl font-black uppercase tracking-tight text-foreground sm:text-3xl">
          Ready, pilot?
        </h2>
        <p className="mx-auto mt-2 max-w-xs text-sm text-muted-foreground">
          Three lives, automatic fire. Drag to dodge and chain kills before the combo cools.
        </p>
      </div>

      <Button size="lg" onClick={onStart} className="h-12 px-8 text-base font-semibold">
        <Play className="h-4 w-4" /> Start run
      </Button>

      <div className="flex flex-wrap items-center justify-center gap-4 text-[11px] text-muted-foreground">
        <span className="inline-flex items-center gap-1.5">
          <MoveHorizontal className="h-3.5 w-3.5 text-primary" /> Drag or â† â†’
        </span>
        <span className="inline-flex items-center gap-1.5">
          <Crosshair className="h-3.5 w-3.5 text-primary" /> Auto-fire
        </span>
      </div>
    </div>
  );
}

/* ===== src/components/game/PausedOverlay.jsx ===== */
import { Link } from "@tanstack/react-router";
import { Play } from "lucide-react";
import { Button } from "@/components/ui/button";

export default function PausedOverlay({ onResume }) {
  return (
    <div className="absolute inset-0 z-20 flex flex-col items-center justify-center gap-4 bg-background/80 p-6 text-center backdrop-blur-sm">
      <p className="font-display text-xl font-black uppercase tracking-[0.24em] text-foreground">
        Paused
      </p>
      <Button onClick={onResume} className="font-semibold">
        <Play className="h-4 w-4" /> Resume
      </Button>
      <Button asChild variant="ghost" size="sm" className="text-muted-foreground">
        <Link to="/">Quit to home</Link>
      </Button>
    </div>
  );
}

/* ===== src/components/game/GameOverPanel.jsx ===== */
import { useEffect, useState } from "react";
import { Link } from "@tanstack/react-router";
import { Check, RotateCcw, Trophy } from "lucide-react";
import { base44 } from "@/api/base44Client";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";

const PILOT_KEY = "arcade_galaxy_pilot";

export default function GameOverPanel({ result, onReplay }) {
  const [name, setName] = useState("");
  const [status, setStatus] = useState("idle");
  const bestMultiplier = 1 + Math.min(4, Math.floor((result.bestCombo || 0) / 4));

  useEffect(() => {
    setName(window.localStorage.getItem(PILOT_KEY) || "");
  }, []);

  const save = async (event) => {
    event.preventDefault();
    const pilot = name.trim().toUpperCase().slice(0, 14);
    if (!pilot || status !== "idle") return;

    setStatus("saving");
    try {
      await base44.entities.HighScore.create({
        player_name: pilot,
        score: result.score,
        wave: result.wave,
      });
      window.localStorage.setItem(PILOT_KEY, pilot);
      setStatus("saved");
    } catch {
      setStatus("error");
    }
  };

  return (
    <div className="absolute inset-0 z-20 flex items-center justify-center overflow-y-auto bg-background/85 p-4 backdrop-blur-sm">
      <div className="w-full max-w-sm rounded-2xl border border-border bg-card p-6 shadow-[0_30px_90px_-40px_hsl(var(--primary)/0.7)]">
        <p className="text-[10px] font-semibold uppercase tracking-[0.26em] text-accent">
          Run complete
        </p>
        <p className="mt-2 font-mono text-5xl font-bold leading-none text-foreground">
          {result.score.toLocaleString("en-US")}
        </p>
        <div className="mt-3 flex flex-wrap gap-x-4 gap-y-1 text-xs text-muted-foreground">
          <span>Wave {result.wave}</span>
          <span>{result.kills} kills</span>
          <span>Best Ã—{bestMultiplier}</span>
        </div>

        <form onSubmit={save} className="mt-6 space-y-2">
          <label
            htmlFor="callsign"
            className="text-[10px] font-semibold uppercase tracking-[0.2em] text-muted-foreground"
          >
            Callsign
          </label>
          <div className="flex gap-2">
            <Input
              id="callsign"
              value={name}
              onChange={(event) => setName(event.target.value)}
              placeholder="ACE"
              maxLength={14}
              autoComplete="off"
              disabled={status !== "idle"}
              className="font-mono uppercase"
            />
            <Button
              type="submit"
              disabled={status !== "idle" || !name.trim()}
              className="shrink-0 font-semibold"
            >
              {status === "saved" ? <Check className="h-4 w-4" /> : "Save"}
            </Button>
          </div>
          {status === "saved" && (
            <p className="flex items-center gap-1.5 text-xs text-primary">
              <Check className="h-3 w-3" /> Score saved to the board.
            </p>
          )}
          {status === "error" && (
            <p className="text-xs text-destructive">Could not save the score. Try again.</p>
          )}
        </form>

        <div className="mt-5 flex items-center gap-2 border-t border-border pt-4">
          <Button onClick={onReplay} variant="secondary" className="flex-1 font-semibold">
            <RotateCcw className="h-4 w-4" /> Play again
          </Button>
          <Button asChild variant="outline" className="flex-1">
            <Link to="/scores">
              <Trophy className="h-4 w-4" /> Scores
            </Link>
          </Button>
        </div>
      </div>
    </div>
  );
}

/* ===== src/routes/play.jsx ===== */
import { createFileRoute, Link } from "@tanstack/react-router";
import { ArrowLeft, Pause, Shield, Sparkles, Trophy, Zap } from "lucide-react";
import GameStage from "@/components/game/GameStage";

export const Route = createFileRoute("/play")({
  ssr: false,
  head: () => ({
    meta: [
      { title: "Play â€” Arcade Galaxy" },
      {
        name: "description",
        content:
          "Fly the last ship in the galaxy: dodge the swarm, auto-fire through waves and chain combos for the high score.",
      },
    ],
  }),
  component: PlayPage,
});

function PlayPage() {
  return (
    <div className="starfield min-h-screen overflow-hidden">
      <div className="nebula" aria-hidden="true" />

      <header className="relative z-10 mx-auto flex max-w-6xl items-center justify-between px-4 py-5 sm:px-6">
        <Link
          to="/"
          className="inline-flex items-center gap-2 text-sm font-medium text-muted-foreground transition-colors hover:text-foreground"
        >
          <ArrowLeft className="h-4 w-4" /> Home
        </Link>
        <span className="font-display text-[11px] font-bold uppercase tracking-[0.28em] text-foreground">
          Arcade Galaxy
        </span>
        <Link
          to="/scores"
          className="inline-flex items-center gap-1.5 text-sm font-medium text-muted-foreground transition-colors hover:text-foreground"
        >
          <Trophy className="h-4 w-4" /> Scores
        </Link>
      </header>

      <main className="relative z-10 mx-auto max-w-6xl px-4 pb-16 sm:px-6">
        <div className="grid gap-5 lg:grid-cols-[1fr_260px] lg:items-start">
          <GameStage />

          <aside className="space-y-3">
            <div className="rounded-xl border border-border bg-card/70 p-4">
              <h2 className="text-[10px] font-semibold uppercase tracking-[0.22em] text-muted-foreground">
                Controls
              </h2>
              <ul className="mt-3 space-y-2.5 text-sm text-foreground">
                <li className="flex items-center justify-between gap-3">
                  <span className="text-muted-foreground">Move</span>
                  <span className="font-mono text-xs">Drag / â† â†’</span>
                </li>
                <li className="flex items-center justify-between gap-3">
                  <span className="text-muted-foreground">Fire</span>
                  <span className="font-mono text-xs">Automatic</span>
                </li>
                <li className="flex items-center justify-between gap-3">
                  <span className="inline-flex items-center gap-1.5 text-muted-foreground">
                    <Pause className="h-3.5 w-3.5" /> Pause
                  </span>
                  <span className="font-mono text-xs">Esc</span>
                </li>
              </ul>
            </div>

            <div className="rounded-xl border border-border bg-card/70 p-4">
              <h2 className="text-[10px] font-semibold uppercase tracking-[0.22em] text-muted-foreground">
                Power-ups
              </h2>
              <ul className="mt-3 space-y-2.5 text-sm">
                <li className="flex items-center gap-2 text-muted-foreground">
                  <Shield className="h-4 w-4 text-chart-4" />
                  <span className="text-foreground">Shield</span> absorbs one hit
                </li>
                <li className="flex items-center gap-2 text-muted-foreground">
                  <Zap className="h-4 w-4 text-chart-3" />
                  <span className="text-foreground">Rapid</span> doubles fire rate
                </li>
                <li className="flex items-center gap-2 text-muted-foreground">
                  <Sparkles className="h-4 w-4 text-chart-2" />
                  <span className="text-foreground">Spread</span> three-way shot
                </li>
              </ul>
            </div>

            <div className="rounded-xl border border-border bg-card/70 p-4 text-sm text-muted-foreground">
              Every quick kill raises the multiplier, up to Ã—5. Let the combo cool and it resets.
            </div>
          </aside>
        </div>
      </main>
    </div>
  );
}
