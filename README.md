# Lucas Nunes dos Santos

Engineering student at **ITA – Instituto Tecnológico de Aeronáutica** (Brazil, 2025–2029).
I build data and AI tools for financial markets: official data only, honest out-of-sample tests,
and AI whose output is always checked by code.

> The model points where to look, AI reads and explains, code verifies, the analyst decides.

## Projects

| Project | What it does | Stack |
|---|---|---|
| [Raio-X dos Fundos](https://github.com/nunes144/raio-x-fundos) | Public site with an X-ray of ~8,000 Brazilian investment funds (R$ 5.9 trillion), rebuilt every day from CVM open data: real return vs. CDI, rank among peers with survivorship bias shown, mirror funds and a "disguised Ibovespa" test (37 of 966 equity funds). AI reads the bylaws of every fund and answers four questions, each backed by a quote the code finds in the document (91% pass the check), and a daily monitor flags fee, manager and bylaw changes. [Live site](https://nunes144.github.io/raio-x-fundos/) | Python, DuckDB, JavaScript, GitHub Actions, Claude API |
| [risco-quebra-b3](https://github.com/nunes144/risco-quebra-b3) | Predicts which B3 companies may file for judicial recovery or bankruptcy within 12 months. Out-of-sample AUC 0.90; flagged 18 of 23 crises in 2020–2024. Two AI agents read CVM filings and write a report per company, with every quote and number checked by code. | Python, scikit-learn, DuckDB, Gemini API |
| [leitor-resultados](https://github.com/nunes144/leitor-resultados) | Investment decision support, Embraer case: AI extracts figures from earnings PDFs (measured against a hand-checked answer key), a news radar, a segment model and a DCF valuation with scenarios. | Python, openpyxl, pdfplumber, Gemini API |
| [assistente-carteira](https://github.com/nunes144/assistente-carteira) | Portfolio optimization (minimum variance, max Sharpe, Black-Litterman) with an out-of-sample backtest and an AI news radar. [Live dashboard](https://nunes144.github.io/assistente-carteira/web/) | Python, JavaScript |
| [fundamentos-b3](https://github.com/nunes144/fundamentos-b3) | Point-in-time database of the financial statements of every Brazilian listed company since 2010, from CVM open data. [Live page](https://nunes144.github.io/fundamentos-b3) | Python, DuckDB, SQL |

## Skills

**Languages:** Python, SQL, JavaScript, Java, C/C++ (microcontrollers)<br>
**Data & ML:** pandas, scikit-learn, DuckDB, time-based validation, backtesting<br>
**AI:** LLM APIs (Claude, Gemini), structured extraction, document Q&A with quote verification, AI agents with code verification<br>
**Automation:** GitHub Actions daily pipelines, GitHub Pages, rate-limited API batch jobs<br>
**Finance:** financial statements, investment funds, portfolio optimization, DCF valuation, credit risk

## At ITA

- **ITA Finance** – financial markets club
- **Itandroids** – robotics team, Electronics (embedded systems)
- **Fórmula ITA** – Formula SAE team, Transmission

## Contact

[LinkedIn](https://www.linkedin.com/in/lucas-nunes-dos-santoss) · lucasnunes144@gmail.com

---

### Em português

Estudante de Engenharia no **ITA**. Construo ferramentas de dados e IA para o mercado financeiro, sempre
com dados oficiais, testes honestos fora da amostra e IA conferida pelo código. Os projetos acima estão
documentados em português.

*Projetos de estudo. Nada aqui é recomendação de investimento.*
