document.getElementById('calcular').addEventListener('click', function() {
    const valorHora = parseFloat(document.getElementById('valorHora').value);
    
    // Lista de dias da semana e semanas
    const diasSemana = ['seg', 'ter', 'qua', 'qui', 'sex', 'sab', 'dom'];
    const semanas = [1, 2, 3, 4];
    
    let horasMensais = 0;
    let extrasMensais = 0;
    const jornadaPadraoDiaria = 8; // 8 horas por dia
    const almocoMinutos = 60; // 1 hora de almoço

    // Função para calcular as horas de um dia
    function calcularHorasDiarias(entrada, saida) {
        if (!entrada || !saida) {
            return { horas: 0, extras: 0 };
        }
        
        const [hEntrada, mEntrada] = entrada.split(':').map(Number);
        const [hSaida, mSaida] = saida.split(':').map(Number);
        
        const minutosEntrada = hEntrada * 60 + mEntrada;
        const minutosSaida = hSaida * 60 + mSaida;
        
        let minutosTrabalhados = minutosSaida - minutosEntrada - almocoMinutos;
        
        if (minutosTrabalhados < 0) {
            minutosTrabalhados = 0;
        }

        const horasTrabalhadas = minutosTrabalhados / 60;
        const horasExtras = Math.max(0, horasTrabalhadas - jornadaPadraoDiaria);
        
        return { horas: horasTrabalhadas, extras: horasExtras };
    }

    // Loop para cada semana e dia
    semanas.forEach(semana => {
        diasSemana.forEach(dia => {
            const entradaId = `entrada-${dia}-${semana}`;
            const saidaId = `saida-${dia}-${semana}`;

            const entrada = document.getElementById(entradaId).value;
            const saida = document.getElementById(saidaId).value;

            const resultadoDiario = calcularHorasDiarias(entrada, saida);
            
            horasMensais += resultadoDiario.horas;
            extrasMensais += resultadoDiario.extras;
        });
    });

    // Cálculos finais
    const salarioFinal = (horasMensais * valorHora).toFixed(2);
    
    // Exibe os resultados
    document.getElementById('horasTotais').textContent = `${horasMensais.toFixed(2)} horas`;
    document.getElementById('extrasTotais').textContent = `${extrasMensais.toFixed(2)} horas`;
    document.getElementById('salarioTotal').textContent = `R$ ${salarioFinal}`;
});

// Lógica de Copiar e Colar
let horariosCopiados = null;
const diasSemana = ['seg', 'ter', 'qua', 'qui', 'sex', 'sab', 'dom'];
const semanas = [1, 2, 3, 4];

document.querySelectorAll('.copiar-btn').forEach(button => {
    button.addEventListener('click', function() {
        const diaData = this.getAttribute('data-dia');
        const [dia, semana] = diaData.split('-');
        const entradaId = `entrada-${dia}-${semana}`;
        const saidaId = `saida-${dia}-${semana}`;
        
        const entrada = document.getElementById(entradaId).value;
        const saida = document.getElementById(saidaId).value;
        
        horariosCopiados = { entrada: entrada, saida: saida };
        alert('Horários copiados! Agora toque em um dia para colar.');
    });
});

document.querySelectorAll('.dia').forEach(diaDiv => {
    diaDiv.addEventListener('click', function() {
        if (horariosCopiados) {
            const diaData = this.getAttribute('data-dia');
            const [dia, semana] = diaData.split('-');
            const entradaId = `entrada-${dia}-${semana}`;
            const saidaId = `saida-${dia}-${semana}`;
            
            document.getElementById(entradaId).value = horariosCopiados.entrada;
            document.getElementById(saidaId).value = horariosCopiados.saida;
            alert('Horários colados com sucesso!');
            horariosCopiados = null; // Limpa o buffer
        }
    });
});



body {
    font-family: sans-serif;
    background-color: #f0f2f5;
    color: #333;
    display: flex;
    justify-content: center;
    align-items: flex-start;
    min-height: 100vh;
    margin: 0;
    padding: 20px;
}

.container {
    background-color: #fff;
    padding: 30px;
    border-radius: 10px;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
    max-width: 800px;
    width: 100%;
    text-align: center;
}

h1, h2 {
    color: #007bff;
}

.input-group {
    margin-bottom: 20px;
}

label {
    display: block;
    margin-top: 10px;
    text-align: left;
    font-weight: bold;
}

input {
    width: 100%;
    padding: 8px;
    margin-top: 5px;
    border: 1px solid #ccc;
    border-radius: 5px;
    box-sizing: border-box;
}

.semana-box {
    background-color: #f9f9f9;
    border: 1px solid #e0e0e0;
    border-radius: 8px;
    padding: 15px;
    margin-bottom: 20px;
}

.dias-container {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    justify-content: center;
}

.dia {
    flex-basis: calc(50% - 10px); /* 2 colunas no celular */
    background-color: #fff;
    padding: 10px;
    border: 1px solid #ddd;
    border-radius: 5px;
}

.copiar-btn {
    background-color: #28a745;
    color: white;
    border: none;
    padding: 8px 12px;
    border-radius: 5px;
    cursor: pointer;
    font-size: 14px;
    margin-top: 10px;
    width: 100%;
}

.copiar-btn:hover {
    background-color: #218838;
}

@media (min-width: 600px) {
    .dia {
        flex-basis: calc(33.333% - 10px); /* 3 colunas em telas maiores */
    }
}

button {
    background-color: #007bff;
    color: #fff;
    border: none;
    padding: 12px 20px;
    border-radius: 5px;
    cursor: pointer;
    margin-top: 20px;
    font-size: 16px;
    width: 100%;
}

button:hover {
    background-color: #0056b3;
}

#resultado {
    margin-top: 30px;
    padding-top: 20px;
    border-top: 1px solid #eee;
    text-align: left;
}


<div class="container">
    <h1>Calculadora Salarial Semanal e Mensal</h1>

    <div class="input-group">
        <label for="valorHora">Valor da Hora (R$):</label>
        <input type="number" id="valorHora" value="20" step="0.01">
    </div>

    <div id="semanas-container">
        <div class="semana-box">
            <h2>Semana 1</h2>
            <div class="dias-container">
                <div class="dia" data-dia="seg-1">
                    <h3>Segunda-feira</h3>
                    <label for="entrada-seg-1">Entrada:</label>
                    <input type="time" id="entrada-seg-1" value="08:00">
                    <label for="saida-seg-1">Saída:</label>
                    <input type="time" id="saida-seg-1" value="17:00">
                    <button class="copiar-btn" data-dia="seg-1">Copiar</button>
                </div>
                <div class="dia" data-dia="ter-1">
                    <h3>Terça-feira</h3>
                    <label for="entrada-ter-1">Entrada:</label>
                    <input type="time" id="entrada-ter-1" value="08:00">
                    <label for="saida-ter-1">Saída:</label>
                    <input type="time" id="saida-ter-1" value="17:00">
                    <button class="copiar-btn" data-dia="ter-1">Copiar</button>
                </div>
                 <div class="dia" data-dia="qua-1">
                    <h3>Quarta-feira</h3>
                    <label for="entrada-qua-1">Entrada:</label>
                    <input type="time" id="entrada-qua-1" value="08:00">
                    <label for="saida-qua-1">Saída:</label>
                    <input type="time" id="saida-qua-1" value="17:00">
                    <button class="copiar-btn" data-dia="qua-1">Copiar</button>
                </div>
                <div class="dia" data-dia="qui-1">
                    <h3>Quinta-feira</h3>
                    <label for="entrada-qui-1">Entrada:</label>
                    <input type="time" id="entrada-qui-1" value="08:00">
                    <label for="saida-qui-1">Saída:</label>
                    <input type="time" id="saida-qui-1" value="17:00">
                    <button class="copiar-btn" data-dia="qui-1">Copiar</button>
                </div>
                 <div class="dia" data-dia="sex-1">
                    <h3>Sexta-feira</h3>
                    <label for="entrada-sex-1">Entrada:</label>
                    <input type="time" id="entrada-sex-1" value="08:00">
                    <label for="saida-sex-1">Saída:</label>
                    <input type="time" id="saida-sex-1" value="17:00">
                    <button class="copiar-btn" data-dia="sex-1">Copiar</button>
                </div>
                <div class="dia" data-dia="sab-1">
                    <h3>Sábado</h3>
                    <label for="entrada-sab-1">Entrada:</label>
                    <input type="time" id="entrada-sab-1" value="00:00">
                    <label for="saida-sab-1">Saída:</label>
                    <input type="time" id="saida-sab-1" value="00:00">
                    <button class="copiar-btn" data-dia="sab-1">Copiar</button>
                </div>
                <div class="dia" data-dia="dom-1">
                    <h3>Domingo</h3>
                    <label for="entrada-dom-1">Entrada:</label>
                    <input type="time" id="entrada-dom-1" value="00:00">
                    <label for="saida-dom-1">Saída:</label>
                    <input type="time" id="saida-dom-1" value="00:00">
                    <button class="copiar-btn" data-dia="dom-1">Copiar</button>
                </div>
            </div>
        </div>
        <div class="semana-box">
            <h2>Semana 2</h2>
            <div class="dias-container">
                <div class="dia" data-dia="seg-2">
                    <h3>Segunda-feira</h3>
                    <label for="entrada-seg-2">Entrada:</label>
                    <input type="time" id="entrada-seg-2" value="08:00">
                    <label for="saida-seg-2">Saída:</label>
                    <input type="time" id="saida-seg-2" value="17:00">
                    <button class="copiar-btn" data-dia="seg-2">Copiar</button>
                </div>
                <div class="dia" data-dia="ter-2">
                    <h3>Terça-feira</h3>
                    <label for="entrada-ter-2">Entrada:</label>
                    <input type="time" id="entrada-ter-2" value="08:00">
                    <label for="saida-ter-2">Saída:</label>
                    <input type="time" id="saida-ter-2" value="17:00">
                    <button class="copiar-btn" data-dia="ter-2">Copiar</button>
                </div>
                 <div class="dia" data-dia="qua-2">
                    <h3>Quarta-feira</h3>
                    <label for="entrada-qua-2">Entrada:</label>
                    <input type="time" id="entrada-qua-2" value="08:00">
                    <label for="saida-qua-2">Saída:</label>
                    <input type="time" id="saida-qua-2" value="17:00">
                    <button class="copiar-btn" data-dia="qua-2">Copiar</button>
                </div>
                <div class="dia" data-dia="qui-2">
                    <h3>Quinta-feira</h3>
                    <label for="entrada-qui-2">Entrada:</label>
                    <input type="time" id="entrada-qui-2" value="08:00">
                    <label for="saida-qui-2">Saída:</label>
                    <input type="time" id="saida-qui-2" value="17:00">
                    <button class="copiar-btn" data-dia="qui-2">Copiar</button>
                </div>
                 <div class="dia" data-dia="sex-2">
                    <h3>Sexta-feira</h3>
                    <label for="entrada-sex-2">Entrada:</label>
                    <input type="time" id="entrada-sex-2" value="08:00">
                    <label for="saida-sex-2">Saída:</label>
                    <input type="time" id="saida-sex-2" value="17:00">
                    <button class="copiar-btn" data-dia="sex-2">Copiar</button>
                </div>
                <div class="dia" data-dia="sab-2">
                    <h3>Sábado</h3>
                    <label for="entrada-sab-2">Entrada:</label>
                    <input type="time" id="entrada-sab-2" value="00:00">
                    <label for="saida-sab-2">Saída:</label>
                    <input type="time" id="saida-sab-2" value="00:00">
                    <button class="copiar-btn" data-dia="sab-2">Copiar</button>
                </div>
                <div class="dia" data-dia="dom-2">
                    <h3>Domingo</h3>
                    <label for="entrada-dom-2">Entrada:</label>
                    <input type="time" id="entrada-dom-2" value="00:00">
                    <label for="saida-dom-2">Saída:</label>
                    <input type="time" id="saida-dom-2" value="00:00">
                    <button class="copiar-btn" data-dia="dom-2">Copiar</button>
                </div>
            </div>
        </div>
        <div class="semana-box">
            <h2>Semana 3</h2>
            <div class="dias-container">
                <div class="dia" data-dia="seg-3">
                    <h3>Segunda-feira</h3>
                    <label for="entrada-seg-3">Entrada:</label>
                    <input type="time" id="entrada-seg-3" value="08:00">
                    <label for="saida-seg-3">Saída:</label>
                    <input type="time" id="saida-seg-3" value="17:00">
                    <button class="copiar-btn" data-dia="seg-3">Copiar</button>
                </div>
                <div class="dia" data-dia="ter-3">
                    <h3>Terça-feira</h3>
                    <label for="entrada-ter-3">Entrada:</label>
                    <input type="time" id="entrada-ter-3" value="08:00">
                    <label for="saida-ter-3">Saída:</label>
                    <input type="time" id="saida-ter-3" value="17:00">
                    <button class="copiar-btn" data-dia="ter-3">Copiar</button>
                </div>
                 <div class="dia" data-dia="qua-3">
                    <h3>Quarta-feira</h3>
                    <label for="entrada-qua-3">Entrada:</label>
                    <input type="time" id="entrada-qua-3" value="08:00">
                    <label for="saida-qua-3">Saída:</label>
                    <input type="time" id="saida-qua-3" value="17:00">
                    <button class="copiar-btn" data-dia="qua-3">Copiar</button>
                </div>
                <div class="dia" data-dia="qui-3">
                    <h3>Quinta-feira</h3>
                    <label for="entrada-qui-3">Entrada:</label>
                    <input type="time" id="entrada-qui-3" value="08:00">
                    <label for="saida-qui-3">Saída:</label>
                    <input type="time" id="saida-qui-3" value="17:00">
                    <button class="copiar-btn" data-dia="qui-3">Copiar</button>
                </div>
                 <div class="dia" data-dia="sex-3">
                    <h3>Sexta-feira</h3>
                    <label for="entrada-sex-3">Entrada:</label>
                    <input type="time" id="entrada-sex-3" value="08:00">
                    <label for="saida-sex-3">Saída:</label>
                    <input type="time" id="saida-sex-3" value="17:00">
                    <button class="copiar-btn" data-dia="sex-3">Copiar</button>
                </div>
                <div class="dia" data-dia="sab-3">
                    <h3>Sábado</h3>
                    <label for="entrada-sab-3">Entrada:</label>
                    <input type="time" id="entrada-sab-3" value="00:00">
                    <label for="saida-sab-3">Saída:</label>
                    <input type="time" id="saida-sab-3" value="00:00">
                    <button class="copiar-btn" data-dia="sab-3">Copiar</button>
                </div>
                <div class="dia" data-dia="dom-3">
                    <h3>Domingo</h3>
                    <label for="entrada-dom-3">Entrada:</label>
                    <input type="time" id="entrada-dom-3" value="00:00">
                    <label for="saida-dom-3">Saída:</label>
                    <input type="time" id="saida-dom-3" value="00:00">
                    <button class="copiar-btn" data-dia="dom-3">Copiar</button>
                </div>
            </div>
        </div>
        <div class="semana-box">
            <h2>Semana 4</h2>
            <div class="dias-container">
                <div class="dia" data-dia="seg-4">
                    <h3>Segunda-feira</h3>
                    <label for="entrada-seg-4">Entrada:</label>
                    <input type="time" id="entrada-seg-4" value="08:00">
                    <label for="saida-seg-4">Saída:</label>
                    <input type="time" id="saida-seg-4" value="17:00">
                    <button class="copiar-btn" data-dia="seg-4">Copiar</button>
                </div>
                <div class="dia" data-dia="ter-4">
                    <h3>Terça-feira</h3>
                    <label for="entrada-ter-4">Entrada:</label>
                    <input type="time" id="entrada-ter-4" value="08:00">
                    <label for="saida-ter-4">Saída:</label>
                    <input type="time" id="saida-ter-4" value="17:00">
                    <button class="copiar-btn" data-dia="ter-4">Copiar</button>
                </div>
                 <div class="dia" data-dia="qua-4">
                    <h3>Quarta-feira</h3>
                    <label for="entrada-qua-4">Entrada:</label>
                    <input type="time" id="entrada-qua-4" value="08:00">
                    <label for="saida-qua-4">Saída:</label>
                    <input type="time" id="saida-qua-4" value="17:00">
                    <button class="copiar-btn" data-dia="qua-4">Copiar</button>
                </div>
                <div class="dia" data-dia="qui-4">
                    <h3>Quinta-feira</h3>
                    <label for="entrada-qui-4">Entrada:</label>
                    <input type="time" id="entrada-qui-4" value="08:00">
                    <label for="saida-qui-4">Saída:</label>
                    <input type="time" id="saida-qui-4" value="17:00">
                    <button class="copiar-btn" data-dia="qui-4">Copiar</button>
                </div>
                 <div class="dia" data-dia="sex-4">
                    <h3>Sexta-feira</h3>
                    <label for="entrada-sex-4">Entrada:</label>
                    <input type="time" id="entrada-sex-4" value="08:00">
                    <label for="saida-sex-4">Saída:</label>
                    <input type="time" id="saida-sex-4" value="17:00">
                    <button class="copiar-btn" data-dia="sex-4">Copiar</button>
                </div>
                <div class="dia" data-dia="sab-4">
                    <h3>Sábado</h3>
                    <label for="entrada-sab-4">Entrada:</label>
                    <input type="time" id="entrada-sab-4" value="00:00">
                    <label for="saida-sab-4">Saída:</label>
                    <input type="time" id="saida-sab-4" value="00:00">
                    <button class="copiar-btn" data-dia="sab-4">Copiar</button>
                </div>
                <div class="dia" data-dia="dom-4">
                    <h3>Domingo</h3>
                    <label for="entrada-dom-4">Entrada:</label>
                    <input type="time" id="entrada-dom-4" value="00:00">
                    <label for="saida-dom-4">Saída:</label>
                    <input type="time" id="saida-dom-4" value="00:00">
                    <button class="copiar-btn" data-dia="dom-4">Copiar</button>
                </div>
            </div>
        </div>
    </div>
    
    <button id="calcular">Calcular Salário Mensal</button>

    <div id="resultado">
        <h2>Resultados do Mês:</h2>
        <p>Total de Horas Trabalhadas: <span id="horasTotais"></span></p>
        <p>Total de Horas Extras: <span id="extrasTotais"></span></p>
        <p>Salário Final: <span id="salarioTotal"></span></p>
    </div>
</div>
