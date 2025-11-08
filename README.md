# Atrhur
Para tudo investigação
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Detetive Futurista - RPG de Texto</title>
<style>
    body {
        font-family: 'Arial', sans-serif;
        background-color: #0d0d0d;
        color: #00ffea;
        padding: 20px;
    }
    .container {
        max-width: 700px;
        margin: auto;
    }
    button {
        background-color: #222;
        color: #00ffea;
        border: 1px solid #00ffea;
        padding: 10px 20px;
        margin: 5px;
        cursor: pointer;
    }
    button:hover {
        background-color: #00ffea;
        color: #0d0d0d;
    }
    .choices {
        margin-top: 20px;
    }
    #game-image-container {
        margin-top: 20px;
        text-align: center;
    }
    #game-image {
        max-width: 100%;
        border: 1px solid #00ffea;
        border-radius: 10px;
    }
</style>
</head>
<body>

<div class="container">
    <h1>Detetive Futurista - RPG de Texto</h1>
    <div id="story-text">
        <p>Você acorda em seu apartamento compacto no 42º andar de um arranha-céu. O brilho suave da cidade cibernética inunda seu pequeno quarto. A cafeteira automática já prepara seu café enquanto seu terminal exibe a primeira mensagem do dia.</p>
    </div>
    
    <div id="game-image-container">
        <img id="game-image" src="https://via.placeholder.com/600x300/000000/00ffea?text=Cidade+Futurista" alt="Cenário do Jogo">
    </div>

    <div class="choices">
        <button id="choice1">Abrir o armário minimalista</button>
        <button id="choice2">Checar o terminal de dados</button>
        <button id="choice3">Explorar o apartamento</button>
    </div>
</div>

<script>
const storyText = document.getElementById('story-text');
const gameImage = document.getElementById('game-image');
const choice1 = document.getElementById('choice1');
const choice2 = document.getElementById('choice2');
const choice3 = document.getElementById('choice3');

function updateStory(text, imgSrc, c1Text, c1Handler, c2Text, c2Handler, c3Text, c3Handler) {
    storyText.innerHTML = `<p>${text}</p>`;
    if(imgSrc) gameImage.src = imgSrc;

    if(c1Text){ choice1.style.display="inline-block"; choice1.textContent = c1Text; choice1.onclick = c1Handler; } 
    else choice1.style.display="none";

    if(c2Text){ choice2.style.display="inline-block"; choice2.textContent = c2Text; choice2.onclick = c2Handler; } 
    else choice2.style.display="none";

    if(c3Text){ choice3.style.display="inline-block"; choice3.textContent = c3Text; choice3.onclick = c3Handler; } 
    else choice3.style.display="none";
}

// Funções da história
function handleChoice1(){ 
    updateStory(
        "Você abre o armário e encontra seu uniforme de detetive e um envelope misterioso. O que você faz?",
        "https://via.placeholder.com/600x300/111111/00ffea?text=Armario+Minimalista",
        "Vestir o uniforme", handleWearUniform,
        "Abrir o envelope", handleOpenEnvelope,
        "Voltar para a sala", handleChoice3
    );
}

function handleChoice2(){ 
    updateStory(
        "Você checa o terminal e vê um alerta de emergência: 'Preciso de ajuda. Estou na Zona 3, Setor Industrial.'",
        "https://via.placeholder.com/600x300/111111/00ffea?text=Terminal+de+Dados",
        "Aceitar o caso", handleWearUniform,
        "Ligar para a polícia", handleCallContact,
        "Ignorar a mensagem", handleChoice3
    );
}

function handleChoice3(){ 
    updateStory(
        "Você explora o apartamento. Pequenas anotações holográficas e gadgets esquecidos chamam sua atenção.",
        "https://via.placeholder.com/600x300/111111/00ffea?text=Apartamento",
        "Beber o café", handleChoice2,
        "Ir para a porta de saída", handleExit,
        "Refletir sobre a vida", handleStartQuiz
    );
}

function handleWearUniform(){
    updateStory(
        "Você veste o uniforme de detetive com luzes neon discretas. Está pronto para sair.",
        "https://via.placeholder.com/600x300/222222/00ffea?text=Uniforme+Vestido",
        "Abrir o envelope", handleOpenEnvelope,
        "Checar o terminal de dados", handleChoice2,
        "Ir para a porta de saída", handleExit
    );
}

function handleOpenEnvelope(){
    updateStory(
        "O envelope contém um cartão de acesso de nível 5 e uma única palavra: 'Cuidado'.",
        "https://via.placeholder.com/600x300/222222/00ffea?text=Envelope+Aberto",
        "Ir para a Estação Ômega 7", handleGoToOmega7,
        "Ligar para um contato", handleCallContact,
        "Vestir o uniforme", handleWearUniform
    );
}

function handleExit(){
    updateStory(
        "Você sai do apartamento. O elevador panorâmico desliza para a rua movimentada da cidade futurista.",
        "https://via.placeholder.com/600x300/222222/00ffea?text=Rua+Futurista",
        "Chamar um táxi-aéreo", handleCallTaxi,
        "Pegar o metrô", handleTakeSubway,
        "Voltar para o apartamento", handleChoice3
    );
}

// Transporte
function handleCallTaxi(){
    updateStory(
        "Você chama um táxi-aéreo. O céu está iluminado por drones e neon.",
        "https://via.placeholder.com/600x300/333333/00ffea?text=Taxi+Aereo",
        "CONTINUAR", startGame
    );
}
function handleTakeSubway(){
    updateStory(
        "Você pega o metrô. O túnel passa rapidamente por baixo da cidade iluminada.",
        "https://via.placeholder.com/600x300/333333/00ffea?text=Metro+Subterraneo",
        "CONTINUAR", startGame
    );
}

function handleGoToOmega7(){
    updateStory(
        "ROTA FINAL POR ENQUANTO. Você está dentro da Estação Ômega 7. O mistério continua...",
        "https://via.placeholder.com/600x300/333333/00ffea?text=Estacao+Omega+7",
        "INÍCIO", startGame
    );
}

function handleCallContact(){
    updateStory(
        "Seu contato não atende. Você está sozinho nesta missão.",
        "https://via.placeholder.com/600x300/333333/00ffea?text=Contato+Indisponivel",
        "INÍCIO", startGame
    );
}

// Quiz reflexivo
const quizQuestions = [
    { question: "Se você pudesse recomeçar sua carreira do zero agora, qual seria a primeira habilidade que você buscaria dominar?", options:["Codificação avançada","Habilidades sociais/Diplomacia","Continuaria no caminho atual"] },
    { question: "Qual aspecto da sua vida você priorizaria em um 'recomeço'?", options:["Paz mental","Sucesso material","Conexões interpessoais"] }
];
let currentQuestionIndex = 0;

function handleStartQuiz(){
    currentQuestionIndex=0;
    showQuestion(quizQuestions[currentQuestionIndex]);
}

function showQuestion(q){
    updateStory(
        `[MODO DE REFLEXÃO] ${q.question}`,
        "https://via.placeholder.com/600x300/444444/00ffea?text=Reflexao+Existencial",
        q.options[0], handleNextQuiz,
        q.options[1], handleNextQuiz,
        q.options[2], handleNextQuiz
    );
}

function handleNextQuiz(){
    currentQuestionIndex++;
    if(currentQuestionIndex<quizQuestions.length){
        showQuestion(quizQuestions[currentQuestionIndex]);
    } else {
        updateStory(
            "Sua mente está sobrecarregada com as reflexões, mas o terminal indica que o teste de auto-análise foi concluído. A missão ainda espera!",
            "https://via.placeholder.com/600x300/444444/00ffea?text=Analise+Concluida",
            "Retomar a missão", handleGoToOmega7,
            "Nova reflexão", handleStartQuiz,
            "Voltar para o apartamento", startGame
        );
    }
}

// Inicia jogo
function startGame(){
    updateStory(
        "Você acorda em seu apartamento compacto no 42º andar de um arranha-céu. O brilho suave da cidade cibernética inunda seu pequeno quarto. A cafeteira automática já prepara seu café enquanto seu terminal exibe a primeira mensagem do dia.",
        "https://via.placeholder.com/600x300/000000/00ffea?text=Cidade+Futurista",
        "Abrir o armário minimalista", handleChoice1,
        "Checar o terminal de dados", handleChoice2,
        "Explorar o apartamento", handleChoice3
    );
}

startGame();
</script>

</body>
</html>

