Welcome to the pi_1_univesp_2024 wiki!

Como preparar o ambiente.

# Criar uma pasta local, entrar nela e realizar o checkout do projeto
git checkout https://github.com/victorvsb/pi_1_univesp_2024

# Entrar no diretório do projeto
cd pi_1_univesp_2024

# Instalar e ativar o venv
python -m venv venv

.\venv\Scripts\activate

# Instalar os pacotes necessários
pip install -r requirements.txt

# Entrar na pasta do aplicativo e executar a aplicação web
cd app_gerenciador

python manage.py runserver