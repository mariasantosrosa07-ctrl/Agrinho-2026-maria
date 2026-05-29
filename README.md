# Agrinho-2026-maria
projeto Agrinho 1° Ano ITA
<section id="manifesto" class="manifesto-section">
        <div class="manifesto-container">
            <div class="manifesto-text">
                <h3>Agro Forte e Sustentável</h3>
                <blockquote>
                    "A verdadeira força do agro não está apenas na capacidade de alimentar o mundo, mas na sabedoria de proteger a terra que o sustenta. Em 2026, a produtividade caminha lado a lado com a preservação."
                </blockquote>
                <p>O Agrinho2026 celebra a união entre a eficiência do campo e o respeito ao meio ambiente. Mostramos que um ecossistema agrícola forte nasce da inovação tecnológica aplicada ao manejo consciente, garantindo solo fértil, águas limpas e colheitas prósperas para as próximas gerações.</p>
            </div>
            <div class="manifesto-graphic">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="strong-plant-icon">
                    <path d="M12 2A10 10 0 0 0 2 12a9.9 9.9 0 0 0 4.2 8.12A3 3 0 0 1 9 18h6a3 3 0 0 1 2.8 2.12A10 10 0 0 0 22 12 10 10 0 0 0 12 2zm0 14a2 2 0 1 1 0-4 2 2 0 0 1 0 4zm1-6.5V11H11V9.5a1.5 1.5 0 0 1 3 0z"/>
                    <path d="M12 14v8" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
                    <path d="M7 14c2-1 4-1 5 0M17 14c-2-1-4-1-5 0" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
                </svg>
            </div>
        </div>
    </section>
    /* Seção Manifesto Sustentável */
.manifesto-section {
    background-color: var(--verde-escuro);
    color: var(--branco);
    padding: 5rem 2rem;
    position: relative;
    border-top: 5px solid var(--amarelo-ouro);
    border-bottom: 5px solid var(--amarelo-ouro);
}

.manifesto-container {
    max-width: 1100px;
    margin: 0 auto;
    display: grid;
    grid-template-columns: 1.5fr 1fr;
    gap: 4rem;
    align-items: center;
}

.manifesto-text h3 {
    color: var(--amarelo-ouro);
    font-size: 2.2rem;
    margin-bottom: 1.5rem;
    text-transform: uppercase;
    letter-spacing: 1px;
}

.manifesto-text blockquote {
    font-size: 1.5rem;
    font-style: italic;
    line-height: 1.6;
    margin-bottom: 1.5rem;
    border-left: 4px solid var(--amarelo-ouro);
    padding-left: 1.5rem;
    color: var(--amarelo-suave);
}

.manifesto-text p {
    font-size: 1.1rem;
    line-height: 1.6;
    opacity: 0.9;
}

.manifesto-graphic {
    display: flex;
    justify-content: center;
    align-items: center;
}

.strong-plant-icon {
    width: 200px;
    height: 200px;
    fill: var(--amarelo-ouro);
    filter: drop-shadow(0px 4px 10px rgba(0, 0, 0, 0.3));
    animation: pulse 3s infinite ease-in-out;
}

/* Animação sutil para dar vida à planta */
@keyframes pulse {
    0% { transform: scale(1); }
    50% { transform: scale(1.04); }
    100% { transform: scale(1); }
}

/* Ajuste de Responsividade */
@media (max-width: 768px) {
    .manifesto-container {
        grid-template-columns: 1fr;
        text-align: center;
        gap: 2rem;
    }
    .manifesto-text blockquote {
        border-left: none;
        border-top: 2px solid var(--amarelo-ouro);
        border-bottom: 2px solid var(--amarelo-ouro);
        padding: 1rem 0;
    }
    .strong-plant-icon {
        width: 140px;
        height: 140px;
    }
}
