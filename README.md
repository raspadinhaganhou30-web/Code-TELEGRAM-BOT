import telegram
import schedule
import time
import random
import logging
from threading import Thread
from datetime import datetime, timedelta

# ================= CONFIGURAÇÃO =================
TOKEN = "7337195248:AAFyB2QAReKuaU_49A--LKP184XEkBtjdxI"
CHAT_ID = "-1003198115663"
TOPIC_ID = 7

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(message)s',
    handlers=[
        logging.FileHandler('bot_sinais.log'),
        logging.StreamHandler()
    ]
)

bot = telegram.Bot(token=TOKEN)

# ================= BANCO DE DADOS =================
DOMINIOS = ["🥇 @sortuda.com", "💎 @vip.com", "🚀 @ganhei.com", "👑 @sorte.com"]
BONUS = [200, 250, 300, 350]

DICAS = [
    "Fluxo positivo identificado - momento estratégico!",
    "Sistema com alta performance - entrada recomendada!",
    "Horário de pico com retornos consistentes!",
    "Janela de oportunidade exclusiva - ação imediata!",
    "Condições ideais para multiplicação rápida!"
]

# ================= GERADOR DE SINAIS =================
def gerar_sinal():
    try:
        dominio = random.choice(DOMINIOS)
        bonus = random.choice(BONUS)
        confianca = random.randint(83, 96)
        dica = random.choice(DICAS)
        
        hora_atual = datetime.now().strftime("%H:%M")
        hora_proxima = (datetime.now() + timedelta(hours=1)).strftime("%H:%M")
        
        sinal = f"""🕐 SINAL {hora_atual}

🔥 DOMÍNIO: {dominio}
💰 BÔNUS: {bonus}%
🎯 CONFIANÇA: {confianca}% ✅

💡 {dica}

🔄 PRÓXIMO SINAL: {hora_proxima} ⏳

🎪 https://raspadinhawin.org/"""
        
        return sinal
        
    except Exception as e:
        logging.error(f"Erro ao gerar sinal: {e}")
        return None

# ================= ENVIO DE SINAIS =================
def enviar_sinal():
    try:
        sinal = gerar_sinal()
        if sinal:
            keyboard = {
                'inline_keyboard': [[
                    {'text': '🎯 ACESSAR AGORA', 'url': 'https://raspadinhawin.org/'}
                ]]
            }
            
            bot.send_message(
                chat_id=CHAT_ID,
                text=sinal,
                message_thread_id=TOPIC_ID,
                reply_markup=keyboard
            )
            logging.info(f"✅ SINAL ENVIADO - {datetime.now().strftime('%H:%M')}")
            return True
            
    except Exception as e:
        logging.error(f"❌ ERRO NO ENVIO: {e}")
        return False

# ================= AGENDADOR INTELIGENTE =================
def agendar_sinais_23h():
    # AGENDAMENTO PRINCIPAL - A CADA HORA
    for hora in range(24):
        schedule.every().day.at(f"{hora:02d}:00").do(enviar_sinal)
    
    # AGENDAMENTOS EXTRA PARA PICOS
    schedule.every().day.at("23:30").do(enviar_sinal)  # Extra 30min
    schedule.every().day.at("00:30").do(enviar_sinal)  # Madrugada
    
    logging.info("🎯 AGENDADOR CONFIGURADO - 23:00 ÀS 23:30 E A CADA HORA")
    
    # VERIFICAR SE JÁ PASSOU DAS 23:00
    agora = datetime.now()
    if agora.hour >= 23 or agora.hour < 6:
        logging.info("🌙 MODO MADRUGADA ATIVO - ENVIANDO SINAL INICIAL...")
        enviar_sinal()  # Envia imediatamente
    
    while True:
        schedule.run_pending()
        time.sleep(30)  # Verifica a cada 30 segundos

# ================= TESTE INICIAL =================
def teste_inicial():
    logging.info("🧪 EXECUTANDO TESTE INICIAL...")
    if enviar_sinal():
        logging.info("🎉 TESTE BEM-SUCEDIDO! Bot operacional.")
    else:
        logging.error("💥 TESTE FALHOU! Verifique o código.")

# ================= HEALTH CHECK =================
def health_check():
    while True:
        try:
            bot.get_me()
            if datetime.now().minute == 0:  # Log a cada hora
                logging.info("💚 BOT ONLINE - Aguardando próximos sinais")
            time.sleep(60)
        except Exception as e:
            logging.error(f"❌ HEALTH CHECK FALHOU: {e}")
            time.sleep(30)

# ================= INICIALIZAÇÃO =================
if __name__ == "__main__":
    print("=" * 50)
    print("🤖 BOT DE SINAIS - INICIANDO...")
    print("🎯 CONFIGURADO PARA 23:00 + A CADA HORA")
    print("=" * 50)
    
    # Teste inicial
    teste_inicial()
    
    # Iniciar threads
    Thread(target=agendar_sinais_23h, daemon=True).start()
    Thread(target=health_check, daemon=True).start()
    
    # Mantém o programa rodando
    try:
        while True:
            time.sleep(60)
    except KeyboardInterrupt:
        logging.info("⏹️ Bot encerrado pelo usuário")
