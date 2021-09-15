Welcome to the qa-challenger wiki!

Como executar a automação Qa-Challenger Novatics

Verificar a versão do chrome: Version 93.0.4577.82 (Official Build) (64-bit)

Download do chrome drive: ChromeDriver 93.0.4577.63
https://chromedriver.chromium.org/downloads

Clonar o repositório :

Instalar o Python
https://www.python.org/?downloads

Instalar as bibliotecas
Executar no prompt de comando
pip install unittest
pip install html-testRunner
pip install selenium

Executar a command line
python teste.py

 Running tests

----------------------------------------------------------------------
 test_TU01 (qa_challenger.Test_qa_challenger) ... OK (10.227331)s
 test_TU02 (qa_challenger.Test_qa_challenger) ... OK (3.849043)s
 test_TU03 (qa_challenger.Test_qa_challenger) ... OK (10.343454)s
 test_TU04 (qa_challenger.Test_qa_challenger) ... OK (1.943105)s
 test_TU05 (qa_challenger.Test_qa_challenger) ... OK (31.687847)s
 test_TU06 (qa_challenger.Test_qa_challenger) ... OK (0.000000)s
 test_TU07 (qa_challenger.Test_qa_challenger) ... OK (31.307137)s
 test_TU08 (qa_challenger.Test_qa_challenger) ... OK (2.208966)s

----------------------------------------------------------------------
Ran 8 tests in 0:01:31

 OK
 
 Generating HTML reports...
 
  QA-challenger.html

---------------------------------------------------------------------
Ran 0 tests in 0.000s
OK

Após a execução dos testes é gerado o relatório QA-challenger.html no diretório report e print no diretório ScreenShots.
 





