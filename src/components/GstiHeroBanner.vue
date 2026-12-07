<template>
  <section class="gsti-hero gsti-hero--split">
    <div class="gsti-hero-copy">
      <p class="gsti-eyebrow">GSTI · OPERAÇÃO PRISIONAL</p>
      <h1>Gestão de TI que conecta<br><span>cuidado e segurança.</span></h1>
      <p>Infraestrutura, suporte e tecnologia para manter as unidades prisionais conectadas e operacionais.</p>
      <div class="gsti-hero-meta">
        <span class="gsti-live-dot"></span>
        Painel de gestão operacional
      </div>
    </div>

    <RouterLink to="/monitoramento" class="gsti-button hero-button">
      Ver infraestrutura <span aria-hidden="true">→</span>
    </RouterLink>
  </section>
</template>

<style scoped>
.gsti-hero--split {
  position: relative;
  isolation: isolate;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 2rem;
  min-height: 192px;
  padding: 28px;
  overflow: hidden;
  border: 1px solid rgba(76, 210, 222, .35);
  border-radius: 16px;
  color: #f8fbff;
  background-color: #061629;
  background-image:
    linear-gradient(90deg,
      rgba(3, 17, 35, .98) 0%,
      rgba(3, 17, 35, .88) 31%,
      rgba(3, 17, 35, .35) 57%,
      rgba(3, 17, 35, .10) 100%),
    url('/images/banner-hospital-prisional.jpg');
  background-position: center;
  background-size: cover;
}

.gsti-hero-copy {
  position: relative;
  z-index: 1;
  max-width: 570px;
}

.gsti-eyebrow {
  margin: 0 0 10px;
  color: #55e7d2;
  font-size: 11px;
  font-weight: 800;
  letter-spacing: .12em;
  text-transform: uppercase;
}

.gsti-hero-copy h1 {
  margin: 0;
  color: #fff;
  font-size: clamp(24px, 3vw, 34px);
  font-weight: 850;
  line-height: 1.08;
  letter-spacing: -.035em;
}

.gsti-hero-copy h1 span {
  color: #55e7d2;
}

.gsti-hero-copy > p:not(.gsti-eyebrow) {
  max-width: 470px;
  margin: 10px 0 0;
  color: #e2efff;
  font-size: 13px;
  line-height: 1.5;
}

.gsti-hero-meta {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-top: 14px;
  color: #d8f8f3;
  font-size: 11px;
  font-weight: 650;
}

.gsti-live-dot {
  width: 7px;
  height: 7px;
  flex: 0 0 7px;
  border-radius: 50%;
  background: #55e7d2;
  box-shadow: 0 0 0 4px rgba(85, 231, 210, .13), 0 0 12px #55e7d2;
}

.gsti-hero--split .hero-button {
  position: relative;
  z-index: 1;
  flex: 0 0 auto;
  display: inline-flex;
  align-items: center;
  gap: 14px;
  padding: 13px 18px;
  border: 0;
  border-radius: 9px;
  color: #06252d;
  background: linear-gradient(135deg, #69ead6, #26bfae);
  font-size: 12px;
  font-weight: 800;
  text-decoration: none;
  box-shadow: 0 8px 24px rgba(0, 0, 0, .2);
}

.gsti-hero--split .hero-button:hover {
  filter: brightness(1.08);
  transform: translateY(-1px);
}

@media (max-width: 700px) {
  .gsti-hero--split {
    min-height: 250px;
    align-items: flex-start;
    flex-direction: column;
    justify-content: center;
    padding: 22px;
    background-position: 58% center;
  }

  .gsti-hero--split .hero-button {
    margin-top: 2px;
  }
}
</style>
