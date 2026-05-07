api_yatube

cd api_yatube  
python3 -m venv venv  
.\venv\Scripts\Activate.ps1  
pip install -r requirements.txt  
pip install pytest pytest-django  

python3 manage.py migrate  
python3 manage.py runserver  

pip install pytest  
pytest --version  
pytest  