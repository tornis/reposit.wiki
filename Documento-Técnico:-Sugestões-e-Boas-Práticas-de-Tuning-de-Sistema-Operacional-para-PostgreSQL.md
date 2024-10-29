# Introdução
Este documento técnico aborda as melhores práticas e recomendações de configuração para o banco de dados PostgreSQL, projetado para suportar um sistema ERP (Enterprise Resource Planning) de uma grande rede de supermercados. Este sistema ERP desempenha um papel central, gerenciando as operações diárias e fornecendo dados críticos para a tomada de decisões em toda a organização, como controle de estoque, compras, vendas, logística, financeiro e recursos humanos.

Dada a natureza do setor supermercadista, o banco de dados deve ser altamente escalável, com suporte a uma carga de transações intensiva e picos de acesso, especialmente durante horários de alta demanda. Além disso, a necessidade de garantir a integridade dos dados, disponibilidade e desempenho eficiente é essencial para o sucesso da operação e a satisfação dos clientes.

O documento propõe configurações e ajustes para otimizar a performance, confiabilidade e segurança do banco de dados PostgreSQL, considerando aspectos fundamentais como gerenciamento de memória, parâmetros de rede, configuração de armazenamento e políticas de backup, visando atender com eficácia as demandas desse ambiente robusto e complexo.


### 1. Configurações do PostgreSQL (`postgresql.conf`)

#### 1.1 Configurações de Memória

   - **`shared_buffers = 4GB`**: Define a quantidade de memória destinada aos buffers do PostgreSQL. Um valor de 4 GB (cerca de 25% da RAM total) é adequado para garantir um bom desempenho, especialmente em operações de escrita intensiva.
   
   - **`work_mem = 8MB`**: Memória usada para operações de ordenação e junção em consultas. Esse valor de 8 MB permite operações eficientes, sem consumo excessivo de memória.

   - **`maintenance_work_mem = 64MB`**: Memória para operações de manutenção, como `VACUUM` e `CREATE INDEX`. Um valor de 64 MB é suficiente para manter a manutenção em segundo plano.

   - **`effective_cache_size = 8GB`**: Ajuda o otimizador de consultas a estimar a quantidade de cache de arquivos disponível, configurado para 8 GB para refletir a memória do sistema.

#### 1.2 Configurações de `autovacuum` para Tabelas com Alta Taxa de Inserção

   - **`autovacuum_vacuum_threshold`** e **`autovacuum_analyze_threshold`**: Configurados nas tabelas de alta inserção (`tarefastran` e `transmissoresativos`) para evitar acúmulo de tuplas mortas:
     ```sql
     ALTER TABLE tarefastran SET (autovacuum_vacuum_threshold = 1000, autovacuum_analyze_threshold = 500, autovacuum_vacuum_scale_factor = 0.1, autovacuum_analyze_scale_factor = 0.05);
     ALTER TABLE transmissoresativos SET (autovacuum_vacuum_threshold = 1000, autovacuum_analyze_threshold = 500, autovacuum_vacuum_scale_factor = 0.1, autovacuum_analyze_scale_factor = 0.05);
     ```

#### 1.3 Configurações de Checkpoints e WAL

   - **`checkpoint_timeout = 15min`**: Define o tempo entre checkpoints. Configurar para 15 minutos reduz a frequência de checkpoints, equilibrando a carga de I/O.

   - **`checkpoint_completion_target = 0.9`**: Define a porcentagem de tempo disponível para completar o checkpoint. Esse valor ajuda a distribuir a carga de escrita ao longo do tempo.

   - **`wal_buffers = 16MB`**: Configura o tamanho dos buffers de WAL, ajustado para 16 MB, adequado para suportar transações de grande volume.

   - **`max_wal_size = 2GB`** e **`min_wal_size = 1GB`**: Ajustam o tamanho do WAL para reduzir checkpoints frequentes, essencial para operações intensivas de escrita.

#### 1.4 Configurações de Desempenho de Consulta

   - **`random_page_cost = 1.1`** e **`seq_page_cost = 1.0`**: Ajustam o custo de leitura para refletir o uso de armazenamento SSD, ajudando o otimizador a escolher planos de execução mais eficientes.

#### 1.5 Configurações de Logs

   - **`log_destination = 'stderr'`** e **`logging_collector = on`**: Configura a coleta de logs para `stderr`, uma prática comum para sistemas que utilizam coletores de logs.

   - **`log_directory = 'log'`** e **`log_filename = 'postgresql-%Y-%m-%d_%H%M%S.log'`**: Define o diretório e o formato do nome dos arquivos de log, organizando os logs por data e hora.

   - **`log_rotation_age = 1d`** e **`log_rotation_size = 0`**: Roda o log diariamente, facilitando a organização e análise dos registros.

   - **`log_min_messages = error`**: Loga apenas mensagens de erro, reduzindo o volume de logs em produção.

---

### 2. Ajustes e Boas Práticas no Sistema Operacional (SO)

#### 2.1 Configurações de Memória e Swap

   - **Desativar ou Minimizar o Uso de Swap**: O PostgreSQL é sensível a swap, então defina o `swappiness` para zero ou um valor baixo, como `10`:
     ```bash
     echo "vm.swappiness=0" | sudo tee -a /etc/sysctl.conf
     sudo sysctl -p
     ```

   - **Configuração de `vm.dirty_*`**:
     - **`vm.dirty_background_ratio=5`**: Define a porcentagem da memória para iniciar gravações em segundo plano, reduzindo o acúmulo de páginas sujas.
     - **`vm.dirty_ratio=15`**: Define a porcentagem de memória suja que força o sistema a iniciar gravações.

#### 2.2 Configuração do Sistema de Arquivos

   - **Escolha do Sistema de Arquivos**: **Ext4** ou **XFS** são recomendados pela estabilidade e desempenho em operações de escrita.

   - **Montagem com Parâmetros Otimizados**:
     - **Ext4**: Use `data=writeback`, `noatime` e `nodiratime` para otimizar gravações:
       ```bash
       sudo mount -o data=writeback,noatime,nodiratime /dev/<device> /database/postgresql
       ```
     - **XFS**: Configure com `noatime` para reduzir operações de leitura adicionais.

   - **Alinhamento de Partições**: Para SSDs ou SAN, alinhe as partições para evitar penalidades de desempenho.

#### 2.3 Ajustes de Kernel e I/O

   - **Aumento da Fila de Requisições I/O**:
     - Aumente `nr_requests` para melhorar a eficiência de gravações em disco:
       ```bash
       echo "256" | sudo tee /sys/block/<device>/queue/nr_requests
       ```

   - **Scheduler de I/O**: Use o escalonador `noop` ou `deadline` para dispositivos SSD:
     ```bash
     echo "noop" | sudo tee /sys/block/<device>/queue/scheduler
     ```

#### 2.4 Ajustes de Rede e Kernel para Conexões

   - **Aumento do Limite de Arquivos Abertos**:
     - Configure o limite de arquivos abertos em `/etc/security/limits.conf`:
       ```
       postgres soft nofile 65536
       postgres hard nofile 65536
       ```

   - **Configurações de `TCP Keepalive`**:
     - Configure para detectar conexões inativas:
       ```bash
       echo "net.ipv4.tcp_keepalive_time=300" | sudo tee -a /etc/sysctl.conf
       echo "net.ipv4.tcp_keepalive_intvl=30" | sudo tee -a /etc/sysctl.conf
       echo "net.ipv4.tcp_keepalive_probes=5" | sudo tee -a /etc/sysctl.conf
       ```

   - **Ajuste de Limites de Conexões de Rede**:
     - Aumente o limite de conexões simultâneas para suportar picos:
       ```bash
       echo "net.core.somaxconn=4096" | sudo tee -a /etc/sysctl.conf
       echo "net.ipv4.tcp_max_syn_backlog=4096" | sudo tee -a /etc/sysctl.conf
       ```

### Anexo A: Arquivo `postgresql.conf` Ajustado

```conf
# Configurações de Memória
shared_buffers = 4GB                      # Ajustado para cerca de 25% da RAM disponível
work_mem = 8MB                            # Ajustado para suportar operações de ordenação e junção
maintenance_work_mem = 64MB               # Mantido para operações de VACUUM e manutenção
effective_cache_size = 8GB                # Configurado considerando o cache do sistema operacional

# Configurações de Autovacuum para Tabelas com Alta Inserção
# ALTER TABLE tarefastran SET (autovacuum_vacuum_threshold = 1000, autovacuum_analyze_threshold = 500, autovacuum_vacuum_scale_factor = 0.1, autovacuum_analyze_scale_factor = 0.05);
# ALTER TABLE transmissoresativos SET (autovacuum_vacuum_threshold = 1000, autovacuum_analyze_threshold

 = 500, autovacuum_vacuum_scale_factor = 0.1, autovacuum_analyze_scale_factor = 0.05);

# Checkpoints e WAL
checkpoint_timeout = 15min                
checkpoint_completion_target = 0.9        
wal_buffers = 16MB                        
max_wal_size = 2GB                        
min_wal_size = 1GB                        

# Custo de Página
random_page_cost = 1.1                    
seq_page_cost = 1.0                       

# Configurações de Log
log_destination = 'stderr'                
logging_collector = on                    
log_directory = 'log'                     
log_filename = 'postgresql-%Y-%m-%d_%H%M%S.log' 
log_rotation_age = 1d                     
log_rotation_size = 0                     
log_min_messages = error                  
```
Arquivo postgresql.conf ajustado: 
[Clique para baixar](https://raw.githubusercontent.com/tornis/reposit/refs/heads/main/postgresql.conf)
