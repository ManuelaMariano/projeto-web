# Projeto Web: primeiros passos em Flask

Exercícios de aula em que aprendi rotas, templates e formulários com Flask. O projeto seguinte em Flask com banco de dados é a [Biblioteca Virtual](https://github.com/ManuelaMariano/biblioteca-virtual).

![Resultado da calculadora](docs/calculadora.png)

## O que cada rota pratica

| Rota | Conceito |
| --- | --- |
| `/`, `/sobre`, `/curso` | Rotas que devolvem HTML |
| `/idade/<ano>` | Parâmetro com tipo na URL |
| `/calcular/<nome>/<ano>` | Dados enviados a um template |
| `/dicio` | Dicionário e filtros no Jinja |
| `/condicao/<numero>` | Condições e repetição no Jinja |
| `/formulario` | Formulário POST com redirecionamento para `/exibir` |

## Tecnologias

Python, Flask, Jinja, HTML.

## Como executar

```bash
git clone https://github.com/ManuelaMariano/projeto-web.git
cd projeto-web
python -m venv venv
venv\Scripts\activate        # Linux e macOS: source venv/bin/activate
pip install -r requirements.txt
python app.py
```

Abra <http://127.0.0.1:5000/formulario>.

## Próximos passos

- [ ] Tratar a divisão por zero e os campos vazios na calculadora.
- [ ] Usar um template base para evitar HTML repetido.
