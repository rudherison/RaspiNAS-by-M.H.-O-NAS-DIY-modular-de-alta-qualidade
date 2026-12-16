# RaspiNAS-by-M.H.-O-NAS-DIY-modular-de-alta-qualidade
O RaspiNAS é um gabinete feito sob medida para seu Raspberry Pi Home-Lab. Ele combina um design hexagonal moderno com máxima facilidade de manutenção e é projetado para operação contínua e confiável 24 horas por dia, 7 dias por semana.

✨ Destaques & Recursos
Manutenção Inteligente (Base sem Ferramentas): A base é encaixável e pode ser separada da estrutura sem ferramentas. Você pode simplesmente remover toda a unidade base, incluindo o Raspberry Pi.
Controle Inteligente de Ventoinhas: Inclui script Python para um controle PWM dinâmico das ventoinhas Noctua baseado na temperatura da CPU e do HDD.
Rack de HDD Personalizado: Encaixe exato para o WD Elements 2TB e um SSD SSK 128GB (para o sistema operacional).
Estrutura Totalmente Modular: Todas as partes laterais (espessura de parede de 3mm) e a tampa são individualmente removíveis.
Montagem Inteligente: Otimizado para porcas de fusão M2, que podem ser facilmente inseridas por encaixe preciso.
🛠 Lista de Materiais de Hardware (BOM)
Parafusos: M2 x 6mm cabeça redonda (uniforme para todo o gabinete).
Porcas: Porcas de fusão M2 (são pressionadas na estrutura).
Controlador: Raspberry Pi 4 ou 5.
Ventoinhas: 2x Noctua NF-A6x25 5V PWM (60mm).
Hub USB: Hub USB ativo (por exemplo, RSHTECH RSH-516).
Armazenamento: Inicialização por SSD para o SO recomendada (SSK 128GB) + Armazenamento de dados (WD Elements).
E também HDD ou SSD de 2.5'' fácil de montar via trilho adaptador com parafusos Allen M3x 4.
🖥️ Configuração de Software & Script da Ventoinha
Para uma operação perfeita, eu uso:

SO: OpenMediaVault (OMV) para o gerenciamento de arquivos.
Acesso Remoto: Tailscale para acesso seguro sem encaminhamento de portas.
Aplicativo Móvel: Owlfiles para acesso via smartphone.
O controle da ventoinha:

Lógica: As ventoinhas reagem tanto à CPU quanto aos HDDs.
Níveis: 30% operação contínua (Silencioso), 60% a partir de 55°C e 100% potência total a partir de 62°C.
Arranque Rápido: Garante uma partida segura das ventoinhas a partir do repouso.
💻 Controle Inteligente de Ventoinhas (Configuração DIY)
Como MakerWorld não permite o download de scripts, aqui está o código para o controle PWM automático. O script garante que as ventoinhas Noctua permaneçam sussurrantes e só acelerem quando a CPU ou os discos rígidos realmente precisarem.
1. Instalação
Certifique-se de que as ferramentas necessárias estão instaladas no seu Raspberry Pi:
sudo apt update
sudo apt install pigpio smartmontools
sudo systemctl enable pigpiod
sudo systemctl start pigpiod
2. Criar o Script
Crie um arquivo com nano fan_control.py e copie este código para dentro dele:

 

#!/usr/bin/env python3
import time
import pigpio
import subprocess
# --- Configuração ---
PIN = 18             # GPIO18 = Pino 12
PWM_HZ = 25000       # 25kHz
INTERVAL = 3         # Intervalo de medição
# Níveis em porcentagem
Dauerbetrieb = 30    
SILENT_PCT = 60      
FULL_PCT = 100      
# Limites de temperatura
T_SILENT_ON = 55.0
T_SILENT_OFF = 50.0
T_FULL_ON = 62.0
T_FULL_OFF = 59.0
def temp_c():
   with open("/sys/class/thermal/thermal_zone0/temp", "r") as f:
       return int(f.read().strip()) / 1000.0
def get_max_hdd_temp():
   temps = []
   for drive in ['sda', 'sdb', 'sdc']:
       try:
           cmd = f"sudo smartctl -A -n standby /dev/{drive} | grep -i Temperature_Celsius"
           output = subprocess.check_output(cmd, shell=True, encoding="utf-8")
           temps.append(float(output.split()[9]))
       except:
           continue
   return max(temps) if temps else 0
def main():
   pi = pigpio.pi()
   pi.set_mode(PIN, pigpio.OUTPUT)
   pi.set_PWM_frequency(PIN, PWM_HZ)
   state = Dauerbetrieb
   
   try:
       while True:
           t = max(temp_c(), get_max_hdd_temp() + 10) # HDD recebe bônus de 10°C
           if state == Dauerbetrieb and t >= T_SILENT_ON: state = SILENT_PCT
           elif state == SILENT_PCT and t >= T_FULL_ON: state = FULL_PCT
           elif state == FULL_PCT and t <= T_FULL_OFF: state = SILENT_PCT
           elif t <= T_SILENT_OFF: state = Dauerbetrieb
           
           pi.set_PWM_dutycycle(PIN, round(state * 255 / 100))
           time.sleep(INTERVAL)
   except KeyboardInterrupt:
       pi.set_PWM_dutycycle(PIN, 0)
       pi.stop()
if __name__ == "__main__":
   main()
🖨 Dicas de Impressão
Material: PLA ou PETG.
Preenchimento: 20% (Gyroid recomendado).
Montagem: Pressione as porcas M2 firmemente nas aberturas designadas. Se estiverem soltas, uma pequena gota de supercola ajuda.
