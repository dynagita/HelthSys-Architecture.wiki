Atualmente no Brasil, em geral, os prontos socorros trabalham com a classificação de riscos para atendimento em suas unidades. Após realizarem o cadastramento na unidade, o paciente entra em uma fila para consulta de triagem com um enfermeiro, então o enfermeiro faz a classificação do paciente em cinco ou em três níveis, dependendo do sistema aplicado em cada pronto socorro. Estes níveis são <a href="https://github.com/dynagita/architecture-helthsys/wiki/Bibliografia">(ANS, 2012)</a>:
<ol>
   <li>
       Classificação em cinco níveis
       <ol type="a">
         <li>Nível 1 - Manchester Vermelho (Emergente)</li>
         <li>Nível 2 - Manchester Laranja (Muito Urgente)</li>
         <li>Nível 3 - Manchester Amarelo (Urgente)</li>
         <li>Nível 4 - Manchester Verde (Pouco Urgente)</li>
         <li>Nível 5 - Manchester Azul (Não Urgente)</li>
       </ol>
   </li>
   <li>
      Classificação em três níveis
       <ol type="a">
         <li>Nível 1 – Emergente</li>
         <li>Nível 2 – Urgente</li>
         <li>Nível 3 - Não Urgente</li>
       </ol>
   </li>
</ol>

Para estas consultas é necessário um enfermeiro à disposição. Nesta consulta o enfermeiro coleta informações básicas, como os sintomas do paciente, batimentos cardíacos e temperatura. Após a coleta dos dados, em um manual (Saúde) ele verifica a classificação de risco do paciente e coloca uma fita colorida no pulso do paciente que indica a classificação do paciente. 

Em um estudo no hospital Santa Isabel, de janeiro a outubro de 2013, 63,59% dos atendimentos foram realizados em pacientes classificados com níveis três e quatro, conforme figura 1, sendo que 53,62% dos pacientes atendidos tiveram alta e puderam retornar para suas casas. <a href="https://github.com/dynagita/architecture-helthsys/wiki/Bibliografia">(Alves, 2014)</a>.

<div align="center">
<img src="https://github.com/dynagita/architecture-helthsys/blob/main/Wiki/Images/RiskTable.png?raw=true"/><br/>
Figura 1 - Classificação de Risco em Atendimento de Pronto Socorro (Alves, 2014)
</div>


Com estes dados, é possível verificar que as filas de espera dos hospitais estão concentradas entre os níveis urgente e pouco urgente. Avaliando que a grande maioria destes pacientes após o diagnóstico continuou o tratamento em casa, assim, podemos perceber que o diagnóstico precoce dos pacientes nestes níveis diminuiria drasticamente as longas filas nos prontos socorros.
Para auxiliar na análise do problema e auxiliar na solução, foi criada uma Matriz CSD.

<table>
  <thead>
    <tr>
      <th></th>
      <th>Cetezas</th>
      <th>Suposições</th>
      <th>Dúvidas</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan=4>Atores</td>
      <td>Paciente ambulatorial vai ao pronto socorro e demora a receber atendimento.</td>
      <td>Paciente demora a receber atendimento porque sua classificação é de nível mais alto.</td>
      <td>É possível diminuir o tempo de espera de paciente ambulatorial?</td>
    </tr>
    <tr>
      <td>A recepcionista recebe o paciente e faz o cadastramento dele no pronto socorro.</td>
      <td>Paciente consegue informar sua entrada no pronto socorro a um software.</td>
      <td>O paciente possui conhecimento para informar os seus próprios dados no sistema?</td>
    </tr>
    <tr>
      <td>O enfermeiro faz a triagem dos pacientes para fazer a classificação de nível de risco do paciente.</td>
      <td>Enfermeiro não se faz necessário na classificação de nível de risco do paciente.</td>
      <td>É realmente possível eximir o enfermeiro da classificação do nível de risco do paciente?</td>
    </tr>
    <tr>
      <td>O enfermeiro faz utilização de um manual para classificação conforme sintomas coletados.</td>
      <td>Manual pode estar em uma base de conhecimento para guiar um software para realizar a melhor classificação.</td>
      <td>Dado uma base de dados com as classificações, é possível realizar a classificação de risco assertiva?</td>
    </tr>
    <tr>
      <td rowspan=5>Cenário</td>
      <td>Muitos pacientes vão aos prontos socorros e demora nas filas.</td>
      <td>Com a implantação de softwares é possível agilizar os atendimentos diminuindo as filas.</td>
      <td>Será necessário apenas a implantação de softwares para diminuir o tempo de espera?</td>
    </tr>
    <tr>
      <td>Os pacientes precisam ser registrados e passar por uma triagem de classificação para receberem atendimento médico.</td>
      <td>Com a automatização da entrada e classificação dos pacientes, os prontos socorros podem minimizar custos maximizando a produtividade dos funcionários.</td>
      <td>A delegação destas tarefas para o paciente será produtivo?</td>
    </tr>
    <tr>
      <td>Os médicos demandam mais tempo para atendimentos urgentes.</td>
      <td></td>
      <td>Como um software pode auxiliar médicos em atendimentos urgentes?</td>
    </tr>
    <tr>
      <td>Os médicos demandam mais tempo para atendimentos emergenciais e muitas vezes necessitam de um ou mais enfermeiros para auxiliar.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Os médicos gastam muito tempo com atendimentos ambulatoriais, devido à alta demanda nos prontos socorros.</td>
      <td>Um software pode agilizar o atendimento ambulatorial, auxiliando o médico no diagnóstico.</td>
      <td>Um médico confia em um software para auxiliá-lo no diagnóstico?</td>
    </tr>
    <tr>
      <td rowspan=6>Regras</td>
      <td>Paciente deve chegar e informar sua entrada na unidade.</td>
      <td>Caso o paciente tenha dificuldade deve haver alguém para auxiliar.</td>
      <td></td>
    </tr>
    <tr>
      <td>O sistema deve informar que a responsabilidade de informar dados errados para acelerar atendimento podem auxiliar em um diagnóstico errado e isto pode trazer danos com medicações erradas.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Paciente deve informar os seus sintomas.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>O paciente deve coletar a fita e colocar no pulso.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>O sistema deve adicionar o paciente na fila conforme seu nível, prioridade e ordem de chegada.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>No atendimento ambulatorial, o sistema deve encaminhar ao médico o receituário sugerido e diagnóstico caso consiga isolar apenas uma doença que combine com os dados imputados.</td>
      <td>Caso o sistema não consiga definir o diagnóstico devido a mais de uma doença que seja compatível com a análise inicial o sistema deve solicitar exames. Se após o input dos resultados do exame, ainda existir mais de uma possibilidade, o sistema deverá encaminhar todo o histórico do paciente ao médico para análise.</td>
      <td>Um software pode ser licenciado na ANVISA para receitar um remédio?</td>
    </tr>
  </tbody>
</table>

Com a Matriz CSD desenvolvida, para entender melhor as pessoas, objetos, ambientes, mensagens e serviços envolvidos, foi uma matriz POEMS para uma melhor compreensão das rotinas dos prontos socorros:

<table>
  <thead>
    <th>P - Pessoas</th>
    <th>O - Objetos</th>
    <th>E - Ambiente (Enviorment)</th>
    <th>M - Mensagens</th>
    <th>S - Serviços</th>
  </thead>
  <tbody>
    <tr>
      <td>Paciente</td>
      <td>Smartphone</td>
      <td>Pronto socorro</td>
      <td></td>
      <td>Atendimento ambulatorial me pronto socorro</td>
    </tr>
    <tr>
      <td>Recepcionista</td>
      <td>Computador</td>
      <td>Recepção</td>
      <td>Solicitação de dados pessoais</td>
      <td>Cadastramento paciente</td>
    </tr>
    <tr>
      <td rowspan=6>Enfermeiro</td>
      <td>Papel</td>
      <td rowspan=6>Sala Triagem</td>
      <td rowspan=6>Captura de sintomas e dados básicos para classificação</td>
      <td rowspan=6>Classificação do nível de urgência</td>
    </tr>
    <tr>
      <td>Caneta</td>
    </tr>
    <tr>
      <td>Termômetro</td>
    </tr>
    <tr>
      <td>Estetoscópio</td>
    </tr>
    <tr>
      <td>Medidor de Pressão</td>
    </tr>
    <tr>
      <td>Oximetro</td>
    </tr>
    <tr>
      <td rowspan=6>Médico</td>
      <td>Palito</td>
      <td rowspan=6>Consultório</td>
      <td rowspan=6>Diagnóstico</td>
      <td rowspan=6>Atendimento Médico</td>
    </tr>
    <tr>
      <td>Estetoscópio</td>
    </tr>
    <tr>
      <td>Otoscópio</td>
    </tr>
    <tr>
      <td>Algodão</td>
    </tr>
    <tr>
      <td>Papel</td>
    </tr>
    <tr>
      <td>Caneta</td>
    </tr>
  </tbody>
</table>