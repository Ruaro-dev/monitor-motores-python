# monitor-motores-python
#Analise do Código

**_Para INICIAR..._**

**O Código inicia com uma tabela indicando os limites de cada variável**

Variavel | Limite
:--- | ---:
temperatura_max | 80.0
corrente_max | 18.5
vibracao_max | 4.5
rpm_min | 1400
rpm_max | 1800

---

**Em sequência, ele coleta as informaçoes medidas conforme o código:**

```LEITURAS_MOTORES = [
    {"id": "MTR-01", "setor": "Estamparia", "temperatura": 68.4, "corrente": 14.2, "vibracao": 2.1, "rpm": 1750, "potencia_kw": 7.5},
    {"id": "MTR-02", "setor": "Usinagem", "temperatura": 84.7, "corrente": 19.3, "vibracao": 5.2, "rpm": 1690, "potencia_kw": 11.0},
    {"id": "MTR-03", "setor": "Bobinagem", "temperatura": 76.2, "corrente": 17.8, "vibracao": 4.7, "rpm": 1520, "potencia_kw": 5.5},
    {"id": "MTR-04", "setor": "Pintura", "temperatura": 61.0, "corrente": 11.5, "vibracao": 1.8, "rpm": 1780, "potencia_kw": 7.5},
]
```

__Ele finaliza calculando os dados e exibindo o resultado__

>E leva de Objetivo ler os dados do motor, e exibir seu status conforme seu limite...