<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Maison Chevalier — Conciergerie Airbnb · Yonne</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;0,700;1,400;1,600&family=Jost:wght@300;400;500;600&display=swap');

:root {
  --bleu: #1A3C5E;
  --bleu-fonce: #0F2740;
  --or: #C8A96E;
  --or-clair: #E8D5A8;
  --beige: #F5F0E8;
  --beige-2: #EDE6D6;
  --beige-3: #E4DAC8;
  --blanc: #FFFFFF;
  --texte: #2C2C2C;
  --gris: #7A7A7A;
  --vert: #4A7C6F;
}

*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }

body {
  font-family: 'Jost', sans-serif;
  background: var(--beige);
  color: var(--texte);
  line-height: 1.6;
  overflow-x: hidden;
}

/* ─── NAV ─── */
nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 100;
  background: rgba(245,240,232,0.95);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid rgba(200,169,110,0.2);
  padding: 14px 24px;
  display: flex; align-items: center; justify-content: space-between;
}
.nav-brand {
  display: flex; align-items: center; gap: 10px;
}
.nav-logo { width: 36px; height: 36px; }
.nav-name {
  font-family: 'Cormorant Garamond', serif;
  font-size: 16px; font-weight: 700;
  color: var(--bleu); letter-spacing: 1.5px; text-transform: uppercase;
}
.nav-links { display: flex; gap: 24px; align-items: center; }
.nav-links a {
  font-size: 12px; font-weight: 400; color: var(--gris);
  text-decoration: none; letter-spacing: 1px; text-transform: uppercase;
  transition: color 0.2s;
}
.nav-links a:hover { color: var(--bleu); }
.nav-cta {
  background: var(--bleu) !important; color: var(--blanc) !important;
  padding: 8px 18px; border-radius: 6px;
  font-weight: 500 !important;
}
.nav-cta:hover { background: var(--bleu-fonce) !important; }

/* ─── HERO ─── */
.hero {
  min-height: 100vh;
  padding: 120px 24px 80px;
  display: flex; flex-direction: column;
  align-items: center; justify-content: center;
  text-align: center;
  background: linear-gradient(170deg, var(--beige) 0%, var(--blanc) 60%, var(--beige-2) 100%);
  position: relative; overflow: hidden;
}
.hero::before {
  content: '';
  position: absolute; top: -100px; right: -100px;
  width: 500px; height: 500px; border-radius: 50%;
  background: radial-gradient(circle, rgba(200,169,110,0.08) 0%, transparent 70%);
  pointer-events: none;
}
.hero::after {
  content: '';
  position: absolute; bottom: -80px; left: -80px;
  width: 400px; height: 400px; border-radius: 50%;
  background: radial-gradient(circle, rgba(26,60,94,0.05) 0%, transparent 70%);
  pointer-events: none;
}
.hero-eyebrow {
  font-size: 10px; font-weight: 500; color: var(--or);
  letter-spacing: 4px; text-transform: uppercase; margin-bottom: 20px;
}
.hero-logo-big { width: 90px; height: 100px; margin: 0 auto 24px; display: block; }
.hero-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(38px, 8vw, 64px);
  font-weight: 600; color: var(--bleu); line-height: 1.1;
  margin-bottom: 16px; max-width: 700px;
}
.hero-title em { color: var(--or); font-style: italic; }
.hero-sub {
  font-size: 15px; font-weight: 300; color: var(--gris);
  line-height: 1.8; max-width: 480px; margin: 0 auto 32px;
}
.hero-divider {
  width: 48px; height: 2px; background: var(--or);
  margin: 0 auto 32px;
}
.hero-pills {
  display: flex; flex-wrap: wrap; justify-content: center; gap: 10px;
  margin-bottom: 40px;
}
.pill {
  display: inline-flex; align-items: center; gap: 6px;
  background: var(--blanc); border: 1px solid rgba(200,169,110,0.3);
  border-radius: 24px; padding: 7px 16px;
  font-size: 12px; color: var(--bleu); font-weight: 400;
  box-shadow: 0 2px 8px rgba(0,0,0,0.04);
}
.pill-dot { width: 5px; height: 5px; border-radius: 50%; background: var(--or); flex-shrink: 0; }
.hero-btns { display: flex; flex-wrap: wrap; justify-content: center; gap: 12px; }
.btn-primary {
  background: var(--bleu); color: var(--blanc);
  padding: 16px 32px; border-radius: 8px; border: none;
  font-family: 'Jost', sans-serif; font-size: 13px;
  font-weight: 500; letter-spacing: 1.5px; text-transform: uppercase;
  cursor: pointer; text-decoration: none; display: inline-block;
  transition: all 0.2s;
  box-shadow: 0 4px 16px rgba(26,60,94,0.2);
}
.btn-primary:hover { background: var(--bleu-fonce); transform: translateY(-2px); box-shadow: 0 8px 24px rgba(26,60,94,0.25); }
.btn-secondary {
  background: transparent; color: var(--bleu);
  padding: 15px 32px; border-radius: 8px;
  border: 1.5px solid rgba(26,60,94,0.25);
  font-family: 'Jost', sans-serif; font-size: 13px;
  font-weight: 500; letter-spacing: 1.5px; text-transform: uppercase;
  cursor: pointer; text-decoration: none; display: inline-block;
  transition: all 0.2s;
}
.btn-secondary:hover { border-color: var(--bleu); background: rgba(26,60,94,0.04); }

/* ─── SECTIONS ─── */
section { padding: 80px 24px; }
.section-inner { max-width: 900px; margin: 0 auto; }
.section-eyebrow {
  font-size: 10px; font-weight: 500; color: var(--or);
  letter-spacing: 4px; text-transform: uppercase;
  margin-bottom: 12px; display: block;
}
.section-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(28px, 5vw, 42px); font-weight: 600;
  color: var(--bleu); line-height: 1.2; margin-bottom: 16px;
}
.section-title em { font-style: italic; color: var(--or); }
.section-sub {
  font-size: 14px; font-weight: 300; color: var(--gris);
  line-height: 1.8; max-width: 560px; margin-bottom: 48px;
}

/* ─── PROMESSE ─── */
.promesse { background: var(--blanc); }
.promesse-grid {
  display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 24px; margin-top: 48px;
}
.promesse-card {
  background: var(--beige); border-radius: 16px;
  padding: 28px 24px; border: 1px solid rgba(200,169,110,0.15);
  transition: transform 0.2s, box-shadow 0.2s;
}
.promesse-card:hover { transform: translateY(-4px); box-shadow: 0 12px 32px rgba(0,0,0,0.06); }
.promesse-icon { font-size: 28px; margin-bottom: 14px; display: block; }
.promesse-card-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: 19px; font-weight: 600; color: var(--bleu);
  margin-bottom: 8px;
}
.promesse-card-text { font-size: 13px; font-weight: 300; color: var(--gris); line-height: 1.7; }

/* ─── FORMULES ─── */
.formules { background: var(--beige-2); }
.formules-grid {
  display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 24px; align-items: stretch;
}
.formule-card {
  background: var(--blanc); border-radius: 20px;
  border: 1.5px solid rgba(200,169,110,0.15);
  padding: 32px 28px; display: flex; flex-direction: column;
  position: relative; overflow: hidden;
  transition: transform 0.2s, box-shadow 0.2s;
}
.formule-card:hover { transform: translateY(-4px); box-shadow: 0 16px 40px rgba(0,0,0,0.08); }
.formule-card.featured {
  background: var(--bleu); border-color: var(--or);
  box-shadow: 0 8px 32px rgba(26,60,94,0.2);
}
.formule-card.featured:hover { box-shadow: 0 20px 48px rgba(26,60,94,0.28); }
.featured-badge {
  position: absolute; top: 20px; right: -28px;
  background: var(--or); color: var(--blanc);
  font-size: 9px; font-weight: 600; letter-spacing: 1.5px;
  text-transform: uppercase; padding: 5px 36px;
  transform: rotate(45deg); transform-origin: center;
}
.formule-eyebrow {
  font-size: 10px; font-weight: 500; letter-spacing: 3px;
  text-transform: uppercase; margin-bottom: 10px;
  color: var(--or);
}
.formule-name {
  font-family: 'Cormorant Garamond', serif;
  font-size: 26px; font-weight: 700; color: var(--bleu);
  margin-bottom: 6px; line-height: 1.1;
}
.formule-card.featured .formule-name { color: var(--blanc); }
.formule-tagline {
  font-size: 12px; font-weight: 300; color: var(--gris);
  margin-bottom: 24px; line-height: 1.5;
}
.formule-card.featured .formule-tagline { color: rgba(255,255,255,0.65); }

.formule-prix-block { margin-bottom: 24px; }
.formule-commission {
  font-family: 'Cormorant Garamond', serif;
  font-size: 42px; font-weight: 700; color: var(--bleu); line-height: 1;
}
.formule-card.featured .formule-commission { color: var(--or); }
.formule-commission span { font-size: 18px; font-weight: 400; }
.formule-mise-en-service {
  font-size: 12px; color: var(--gris); margin-top: 4px;
}
.formule-card.featured .formule-mise-en-service { color: rgba(255,255,255,0.55); }
.formule-mise-label {
  font-size: 11px; font-weight: 500; color: var(--or);
  letter-spacing: 1px; text-transform: uppercase;
  margin-bottom: 4px;
}

.formule-divider {
  height: 1px; background: rgba(200,169,110,0.2);
  margin: 20px 0;
}
.formule-card.featured .formule-divider { background: rgba(255,255,255,0.15); }

.formule-services { list-style: none; flex: 1; margin-bottom: 28px; }
.formule-services li {
  display: flex; align-items: flex-start; gap: 10px;
  font-size: 13px; color: var(--texte); margin-bottom: 10px;
  line-height: 1.4;
}
.formule-card.featured .formule-services li { color: rgba(255,255,255,0.85); }
.check {
  width: 18px; height: 18px; border-radius: 50%;
  background: rgba(200,169,110,0.15); flex-shrink: 0;
  display: flex; align-items: center; justify-content: center;
  margin-top: 1px;
}
.formule-card.featured .check { background: rgba(200,169,110,0.25); }
.check::before { content: '✓'; font-size: 10px; color: var(--or); font-weight: 600; }

.mis-en-service-detail {
  background: rgba(200,169,110,0.08);
  border: 1px solid rgba(200,169,110,0.2);
  border-radius: 10px; padding: 14px 16px; margin-bottom: 24px;
}
.formule-card.featured .mis-en-service-detail {
  background: rgba(255,255,255,0.07);
  border-color: rgba(255,255,255,0.15);
}
.mis-label {
  font-size: 10px; font-weight: 600; color: var(--or);
  letter-spacing: 2px; text-transform: uppercase; margin-bottom: 8px;
}
.mis-items { display: flex; flex-wrap: wrap; gap: 6px; }
.mis-item {
  font-size: 11px; color: var(--bleu);
  background: rgba(26,60,94,0.06);
  border-radius: 12px; padding: 3px 10px;
}
.formule-card.featured .mis-item {
  color: rgba(255,255,255,0.8);
  background: rgba(255,255,255,0.1);
}

.btn-formule {
  width: 100%; padding: 14px;
  border-radius: 8px; border: none; cursor: pointer;
  font-family: 'Jost', sans-serif; font-size: 12px;
  font-weight: 500; letter-spacing: 1.5px; text-transform: uppercase;
  transition: all 0.2s; text-decoration: none;
  display: block; text-align: center;
}
.btn-formule-dark {
  background: var(--bleu); color: var(--blanc);
}
.btn-formule-dark:hover { background: var(--bleu-fonce); }
.btn-formule-gold {
  background: linear-gradient(135deg, var(--or), #B8924A);
  color: var(--blanc);
  box-shadow: 0 4px 16px rgba(200,169,110,0.3);
}
.btn-formule-gold:hover { transform: translateY(-1px); box-shadow: 0 8px 20px rgba(200,169,110,0.4); }

/* ─── PROCESSUS ─── */
.processus { background: var(--blanc); }
.process-steps { display: flex; flex-direction: column; gap: 0; }
.process-step {
  display: flex; gap: 24px; align-items: flex-start;
  padding: 28px 0;
  border-bottom: 1px solid rgba(200,169,110,0.15);
}
.process-step:last-child { border-bottom: none; }
.process-num {
  font-family: 'Cormorant Garamond', serif;
  font-size: 48px; font-weight: 700; color: var(--or-clair);
  line-height: 1; min-width: 60px; flex-shrink: 0;
}
.process-content { padding-top: 6px; }
.process-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: 20px; font-weight: 600; color: var(--bleu); margin-bottom: 6px;
}
.process-text { font-size: 13px; color: var(--gris); line-height: 1.7; font-weight: 300; }

/* ─── DIAGNOSTIC ─── */
.diagnostic { background: var(--beige-2); }
.diag-wrap {
  background: var(--blanc); border-radius: 24px;
  border: 1px solid rgba(200,169,110,0.2);
  overflow: hidden;
  box-shadow: 0 8px 40px rgba(0,0,0,0.06);
  max-width: 640px; margin: 0 auto;
}
.diag-header {
  background: var(--bleu); padding: 28px 32px; text-align: center;
}
.diag-header-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: 26px; font-weight: 600; color: var(--blanc); margin-bottom: 6px;
}
.diag-header-sub { font-size: 13px; color: rgba(255,255,255,0.6); font-weight: 300; }

.progress-wrap {
  background: var(--beige); padding: 14px 32px;
  border-bottom: 1px solid rgba(200,169,110,0.15);
}
.progress-top { display: flex; justify-content: space-between; margin-bottom: 8px; }
.progress-label { font-size: 10px; font-weight: 500; color: var(--gris); letter-spacing: 1px; text-transform: uppercase; }
.progress-count { font-size: 11px; color: var(--bleu); font-weight: 500; }
.progress-bar { height: 3px; background: var(--beige-3); border-radius: 2px; overflow: hidden; }
.progress-fill {
  height: 100%; border-radius: 2px; width: 0%;
  background: linear-gradient(90deg, var(--bleu), var(--or));
  transition: width 0.5s cubic-bezier(.4,0,.2,1);
}

.diag-body { padding: 32px; }

.question-card { display: none; animation: fadeUp 0.35s ease forwards; }
.question-card.active { display: block; }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}

.q-eyebrow {
  font-size: 10px; font-weight: 500; color: var(--or);
  letter-spacing: 2px; text-transform: uppercase; margin-bottom: 10px;
  display: flex; align-items: center; gap: 6px;
}
.q-text {
  font-family: 'Cormorant Garamond', serif;
  font-size: 22px; font-weight: 600; color: var(--bleu);
  line-height: 1.3; margin-bottom: 8px;
}
.q-hint {
  font-size: 12.5px; color: var(--gris); font-weight: 300;
  margin-bottom: 22px; line-height: 1.6;
  padding-left: 12px; border-left: 2px solid var(--or-clair);
}
.options { display: flex; flex-direction: column; gap: 9px; }
.option {
  display: flex; align-items: flex-start; gap: 13px;
  padding: 13px 16px; background: var(--beige);
  border: 1.5px solid transparent; border-radius: 10px;
  cursor: pointer; transition: all 0.2s;
}
.option:hover { border-color: var(--or); background: #FFFDF8; }
.option.selected { border-color: var(--bleu); background: var(--bleu); }
.option.selected .o-label { color: var(--blanc); }
.option.selected .o-sub { color: rgba(255,255,255,0.55); }
.option.selected .o-dot { background: var(--or); border-color: var(--or); }
.option.selected .o-dot::after { opacity: 1; }
.o-dot {
  width: 19px; height: 19px; min-width: 19px; border-radius: 50%;
  border: 2px solid rgba(26,60,94,0.2); margin-top: 2px; position: relative;
  transition: all 0.2s;
}
.o-dot::after {
  content: ''; position: absolute; top: 50%; left: 50%;
  transform: translate(-50%,-50%);
  width: 7px; height: 7px; border-radius: 50%;
  background: var(--bleu); opacity: 0; transition: opacity 0.2s;
}
.o-label { font-size: 13.5px; font-weight: 400; color: var(--texte); transition: color 0.2s; }
.o-sub { font-size: 11.5px; color: var(--gris); font-weight: 300; margin-top: 2px; transition: color 0.2s; }

.btn-next {
  width: 100%; margin-top: 20px; padding: 15px;
  background: var(--bleu); color: var(--blanc); border: none;
  border-radius: 8px; font-family: 'Jost', sans-serif;
  font-size: 12px; font-weight: 500; letter-spacing: 1.5px;
  text-transform: uppercase; cursor: pointer; transition: all 0.2s;
  opacity: 0.3; pointer-events: none;
}
.btn-next.ready { opacity: 1; pointer-events: all; }
.btn-next.ready:hover { background: var(--bleu-fonce); transform: translateY(-1px); }

/* RESULT */
.result-card { display: none; animation: fadeUp 0.35s ease forwards; }
.result-card.active { display: block; }

.result-score-block {
  background: var(--bleu); border-radius: 16px;
  padding: 28px; text-align: center; margin-bottom: 24px;
}
.score-ring {
  width: 88px; height: 88px; border-radius: 50%;
  border: 3px solid var(--or); margin: 0 auto 16px;
  display: flex; flex-direction: column;
  align-items: center; justify-content: center;
  background: rgba(255,255,255,0.06);
  box-shadow: 0 0 0 8px rgba(200,169,110,0.1);
}
.score-num {
  font-family: 'Cormorant Garamond', serif;
  font-size: 34px; font-weight: 700; color: var(--or); line-height: 1;
}
.score-den { font-size: 11px; color: rgba(255,255,255,0.4); }
.result-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: 20px; font-weight: 600; color: var(--blanc); margin-bottom: 8px;
}
.result-msg { font-size: 13px; color: rgba(255,255,255,0.7); line-height: 1.7; }

.axes-block {
  background: var(--beige); border-radius: 12px;
  padding: 20px; margin-bottom: 20px;
}
.axes-title {
  font-size: 10px; font-weight: 600; color: var(--or);
  letter-spacing: 2px; text-transform: uppercase; margin-bottom: 14px;
}
.axe-row { display: flex; align-items: center; gap: 10px; margin-bottom: 9px; }
.axe-label { font-size: 12px; color: var(--texte); width: 120px; flex-shrink: 0; }
.axe-bar-wrap { flex: 1; height: 5px; background: var(--beige-3); border-radius: 3px; overflow: hidden; }
.axe-bar { height: 100%; border-radius: 3px; transition: width 0.8s cubic-bezier(.4,0,.2,1); }
.axe-bar.good { background: var(--vert); }
.axe-bar.mid { background: var(--or); }
.axe-bar.low { background: #C0614A; }
.axe-score { font-size: 11px; color: var(--gris); width: 26px; text-align: right; }

/* RECOMMANDATIONS AUTO */
.reco-block { margin-bottom: 24px; }
.reco-title {
  font-size: 10px; font-weight: 600; color: var(--bleu);
  letter-spacing: 2px; text-transform: uppercase; margin-bottom: 12px;
}
.reco-item {
  display: flex; gap: 12px; align-items: flex-start;
  background: var(--blanc); border: 1px solid rgba(200,169,110,0.2);
  border-radius: 10px; padding: 14px 16px; margin-bottom: 10px;
}
.reco-icon { font-size: 20px; flex-shrink: 0; margin-top: 1px; }
.reco-content {}
.reco-item-title { font-size: 13px; font-weight: 500; color: var(--bleu); margin-bottom: 3px; }
.reco-item-text { font-size: 12px; color: var(--gris); line-height: 1.6; font-weight: 300; }
.reco-formule-suggest {
  background: linear-gradient(135deg, rgba(26,60,94,0.05), rgba(200,169,110,0.08));
  border: 1px solid rgba(200,169,110,0.3);
  border-radius: 12px; padding: 18px 20px; margin-bottom: 20px;
  text-align: center;
}
.reco-formule-title { font-size: 11px; color: var(--or); letter-spacing: 2px; text-transform: uppercase; margin-bottom: 6px; }
.reco-formule-name {
  font-family: 'Cormorant Garamond', serif;
  font-size: 22px; font-weight: 600; color: var(--bleu);
}
.reco-formule-why { font-size: 12px; color: var(--gris); margin-top: 4px; line-height: 1.5; }

.contact-form { border-top: 1px solid rgba(200,169,110,0.15); padding-top: 20px; }
.contact-form-title {
  font-size: 10px; font-weight: 600; color: var(--gris);
  letter-spacing: 2px; text-transform: uppercase; margin-bottom: 14px;
}
.input-group { margin-bottom: 12px; }
.input-label { display: block; font-size: 10px; font-weight: 500; color: var(--bleu); letter-spacing: 1px; text-transform: uppercase; margin-bottom: 5px; }
.input-field {
  width: 100%; padding: 12px 14px;
  background: var(--beige); border: 1.5px solid rgba(26,60,94,0.1);
  border-radius: 7px; font-family: 'Jost', sans-serif;
  font-size: 14px; color: var(--texte); outline: none; transition: border-color 0.2s;
}
.input-field:focus { border-color: var(--bleu); background: var(--blanc); }
.input-field::placeholder { color: #C8C8C8; }
.btn-submit {
  width: 100%; padding: 16px; margin-top: 12px;
  background: linear-gradient(135deg, var(--or), #B8924A);
  color: var(--blanc); border: none; border-radius: 8px;
  font-family: 'Jost', sans-serif; font-size: 12px;
  font-weight: 500; letter-spacing: 1.5px; text-transform: uppercase;
  cursor: pointer; transition: all 0.2s;
  box-shadow: 0 4px 16px rgba(200,169,110,0.3);
}
.btn-submit:hover { transform: translateY(-2px); box-shadow: 0 8px 24px rgba(200,169,110,0.4); }
.privacy { text-align: center; font-size: 11px; color: var(--gris); margin-top: 8px; }

/* MERCI */
.merci-card { display: none; animation: fadeUp 0.35s ease forwards; text-align: center; padding: 20px 0; }
.merci-card.active { display: block; }
.merci
