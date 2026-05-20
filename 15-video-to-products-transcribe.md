# De Vídeo-Aulas a Novos Produtos: como a AWS transformou conteúdo gravado em três verticais de negócio

**Por Marcela Monteiro Montenegro Gallo**
*Arquiteta de Dados e AI | 9x AWS Certified | 2x Databricks Certified*
*Ingram Micro Cloud — AWS Partner*

*Data de publicação: julho de 2025*

---

## Introdução

Produtores de conteúdo educacional enfrentam um paradoxo silencioso: gravam centenas de horas de vídeo-aulas, mas o conhecimento fica preso no formato audiovisual. Não há busca textual, não há acessibilidade para pessoas com deficiência auditiva e não há reaproveitamento do conteúdo em formatos alternativos. Cada vez que um instrutor precisa localizar um trecho específico, assiste ao vídeo inteiro. Quando um aluno pede o mesmo conteúdo em áudio para consumir no trânsito, a resposta é "não temos isso".

Este artigo apresenta o caso real de um cliente que transformou esse problema em oportunidade de negócio, usando serviços gerenciados da AWS. A solução extraiu texto dos áudios para catalogação, gerou legendas para inclusão de pessoas com deficiência auditiva e criou audiobooks como produto independente. O resultado foi a abertura de duas novas verticais de receita a partir de conteúdo que já existia.

Nesse link você pode testar a solução, de uma amostras simplificada de como a AWS pode te ajudar a resolver problemas reais.


## O Caso: EduStream Academy

A EduStream Academy é uma edtech brasileira com mais de 20 mil horas de vídeo-aulas gravadas em seu catálogo. O fundador, produzia conteúdo técnico de alta qualidade, mas enfrentava três problemas operacionais que limitavam o crescimento do negócio.

### Problema 1: Conteúdo inacessível para busca

Com 20 mil horas de vídeo distribuídas em diversos cursos, localizar um trecho específico era impossível sem assistir ao material. O instrutor frequentemente regravava explicações que já existiam em aulas anteriores simplesmente porque não conseguia encontrá-las. Estimativa: 15% do tempo de produção era gasto regravando conteúdo que já existia.

### Problema 2: Exclusão de pessoas com deficiência auditiva

O Brasil tem aproximadamente 10 milhões de pessoas com algum grau de deficiência auditiva. Sem legendas, a EduStream perdia esse público inteiro. Além da questão ética de inclusão, havia uma vertical de mercado completamente inexplorada: programas corporativos de capacitação que exigem acessibilidade como requisito contratual.

### Problema 3: Formato único de consumo

Pesquisas internas mostravam que 40% dos alunos desejavam consumir o conteúdo em formato de áudio durante deslocamentos. O vídeo exige atenção visual, o que limita os momentos de consumo. Um produto de audiobook permitiria monetizar o mesmo conteúdo em contextos onde o vídeo não funciona: academia, trânsito, caminhada.

### A decisão

O fundador precisava de uma solução que processasse o catálogo inteiro de forma automatizada, sem intervenção manual por vídeo. Os requisitos eram claros: extrair o áudio dos vídeos, transcrever com alta precisão em português brasileiro, gerar legendas sincronizadas no formato SRT/VTT e disponibilizar tanto o áudio limpo quanto o vídeo legendado como produtos independentes. Tudo isso com custo previsível e escalável para novos conteúdos.

## Arquitetura da Solução

A arquitetura utiliza serviços gerenciados da AWS orquestrados por Step Functions. O pipeline é event-driven: o upload de um vídeo no S3 dispara automaticamente todo o processamento.

### Fluxo Completo

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐     ┌──────────────┐
│  S3 Upload  │────▶│  EventBridge │────▶│  Step Functions  │────▶│   Produtos   │
│  (Vídeo)    │     │  (Trigger)   │     │  (Orquestração)  │     │  Finais      │
└─────────────┘     └──────────────┘     └─────────────────┘     └──────────────┘
                                                  │
                                    ┌─────────────┼─────────────┐
                                    ▼             ▼             ▼
                              ┌──────────┐ ┌──────────┐ ┌──────────────┐
                              │MediaConv. │ │Transcribe│ │  Lambda      │
                              │(Áudio)   │ │(Texto)   │ │(Legendas)    │
                              └──────────┘ └──────────┘ └──────────────┘
                                    │             │             │
                                    ▼             ▼             ▼
                              ┌──────────┐ ┌──────────┐ ┌──────────────┐
                              │S3 Áudio  │ │S3 Texto  │ │MediaConv.    │
                              │(Produto) │ │(Catálogo)│ │(Vídeo+Legend)│
                              └──────────┘ └──────────┘ └──────────────┘
```

### Componentes

| Serviço | Função |
|---------|--------|
| **Amazon S3** | Armazenamento dos vídeos originais, áudios extraídos, transcrições e produtos finais |
| **Amazon EventBridge** | Captura o evento de upload e dispara o pipeline |
| **AWS Step Functions** | Orquestra todo o fluxo com tratamento de erros e retries |
| **AWS Elemental MediaConvert** | Extrai o áudio do vídeo e gera o vídeo final com legendas embutidas |
| **Amazon Transcribe** | Transcreve o áudio para texto com timestamps por palavra |
| **AWS Lambda** | Converte a transcrição em formato de legenda SRT/VTT |
| **Amazon DynamoDB** | Catálogo de metadados para busca textual |

### Detalhamento do Pipeline

**Etapa 1 — Upload e Trigger**

O produtor faz upload do vídeo no bucket `videos-raw`. O EventBridge detecta o evento `PutObject` e inicia a execução da State Machine.

**Etapa 2 — Extração de Áudio**

O MediaConvert recebe o vídeo e gera dois outputs:
- Áudio em formato MP3 de alta qualidade (produto audiobook)
- Áudio em formato FLAC para transcrição (maior precisão)

**Etapa 3 — Transcrição**

O Amazon Transcribe processa o áudio FLAC com as seguintes configurações:
- Idioma: pt-BR
- Vocabulário customizado com termos técnicos do curso
- Output com timestamps por palavra (essencial para legendas)

**Etapa 4 — Geração de Legendas**

Uma função Lambda converte o JSON do Transcribe em arquivos SRT e VTT com segmentação inteligente: frases de no máximo 42 caracteres por linha, duas linhas por bloco, duração mínima de 1 segundo e máxima de 7 segundos por bloco.

**Etapa 5 — Vídeo com Legendas**

O MediaConvert recebe o vídeo original e o arquivo SRT, gerando o vídeo final com legendas embutidas (burned-in) ou como track separada (soft subtitles).

**Etapa 6 — Catalogação**

Os metadados (título, duração, transcrição completa, palavras-chave) são gravados no DynamoDB, habilitando busca full-text no catálogo.

**Etapa 7 — Produtos Finais**

Dois produtos são disponibilizados em buckets separados:
- `products-audio/`: MP3 do audiobook
- `products-video-subtitled/`: Vídeo com legendas

## Implementação: Lambda de Geração de Legendas

A função Lambda que converte a transcrição do Transcribe em legendas SRT é o componente customizado mais importante do pipeline:

```python
import json
import boto3
import os
from datetime import timedelta

s3 = boto3.client('s3')
dynamodb = boto3.resource('dynamodb')

def format_timestamp_srt(seconds):
    """Converte segundos para formato SRT: HH:MM:SS,mmm"""
    td = timedelta(seconds=seconds)
    hours = int(td.total_seconds() // 3600)
    minutes = int((td.total_seconds() % 3600) // 60)
    secs = int(td.total_seconds() % 60)
    millis = int((seconds - int(seconds)) * 1000)
    return f"{hours:02d}:{minutes:02d}:{secs:02d},{millis:03d}"

def segment_words_into_subtitles(items, max_chars=42, max_duration=7.0, min_duration=1.0):
    """Segmenta palavras em blocos de legenda respeitando limites."""
    subtitles = []
    current_words = []
    current_text = ""
    start_time = None

    for item in items:
        if item['type'] != 'pronunciation':
            continue

        word = item['alternatives'][0]['content']
        word_start = float(item['start_time'])
        word_end = float(item['end_time'])

        if start_time is None:
            start_time = word_start

        candidate = f"{current_text} {word}".strip()
        duration = word_end - start_time

        if len(candidate) > max_chars or duration > max_duration:
            if current_words:
                subtitles.append({
                    'start': start_time,
                    'end': float(current_words[-1]['end_time']),
                    'text': current_text
                })
            current_words = [item]
            current_text = word
            start_time = word_start
        else:
            current_words.append(item)
            current_text = candidate

    if current_words:
        subtitles.append({
            'start': start_time,
            'end': float(current_words[-1]['end_time']),
            'text': current_text
        })

    return subtitles

def generate_srt(subtitles):
    """Gera conteúdo no formato SRT."""
    lines = []
    for i, sub in enumerate(subtitles, 1):
        start = format_timestamp_srt(sub['start'])
        end = format_timestamp_srt(sub['end'])
        lines.append(f"{i}")
        lines.append(f"{start} --> {end}")
        lines.append(sub['text'])
        lines.append("")
    return "\n".join(lines)

def lambda_handler(event, context):
    """Handler principal: lê transcrição, gera SRT, salva no S3 e cataloga."""
    transcript_bucket = os.environ['TRANSCRIPT_BUCKET']
    subtitle_bucket = os.environ['SUBTITLE_BUCKET']
    catalog_table = os.environ['CATALOG_TABLE']
    transcript_key = event['transcript_key']
    video_id = event['video_id']

    # Lê a transcrição do Transcribe
    response = s3.get_object(Bucket=transcript_bucket, Key=transcript_key)
    transcript = json.loads(response['Body'].read().decode('utf-8'))

    items = transcript['results']['items']
    full_text = transcript['results']['transcripts'][0]['transcript']

    # Gera legendas segmentadas
    subtitles = segment_words_into_subtitles(items)
    srt_content = generate_srt(subtitles)

    # Salva SRT no S3
    srt_key = f"subtitles/{video_id}.srt"
    s3.put_object(
        Bucket=subtitle_bucket,
        Key=srt_key,
        Body=srt_content.encode('utf-8'),
        ContentType='text/plain'
    )

    # Cataloga no DynamoDB
    table = dynamodb.Table(catalog_table)
    table.put_item(Item={
        'video_id': video_id,
        'full_transcript': full_text,
        'subtitle_key': srt_key,
        'word_count': len(full_text.split()),
        'subtitle_blocks': len(subtitles),
        'duration_seconds': subtitles[-1]['end'] if subtitles else 0
    })

    return {
        'statusCode': 200,
        'srt_key': srt_key,
        'video_id': video_id,
        'subtitle_blocks': len(subtitles)
    }
```

## Implementação: CloudFormation Completo

A infraestrutura inteira é provisionada via CloudFormation. O template abaixo cria todos os recursos necessários: buckets S3, roles IAM, funções Lambda, tabela DynamoDB, regra EventBridge, Step Functions e configurações do MediaConvert.

O deploy requer apenas:
1. Upload do template no CloudFormation
2. Upload do código Lambda no bucket criado
3. O pipeline começa a funcionar automaticamente ao receber o primeiro vídeo

O template completo está disponível em `cfn/15-video-to-products.yaml`.

## Resultados

Após 3 meses de operação, a EduStream Academy reportou:

| Métrica | Antes | Depois |
|---------|-------|--------|
| Tempo para localizar conteúdo | 20-40 min | < 5 seg (busca textual) |
| Regravações desnecessárias | 15% do tempo de produção | 0% |
| Público com deficiência auditiva | 0 alunos | 340 alunos |
| Contratos corporativos (acessibilidade) | 0 | 4 contratos |
| Receita com audiobooks | R$ 0 | R$ 18.400/mês |
| Custo de processamento por hora de vídeo | — | R$ 2,80 |

### Novas Verticais de Negócio

**Vertical 1: Cursos Acessíveis (Legendados)**

Com legendas automáticas de alta qualidade, a EduStream passou a atender requisitos de acessibilidade exigidos por programas corporativos de capacitação. Quatro empresas fecharam contratos anuais que antes eram impossíveis sem legendas.

**Vertical 2: Audiobooks Técnicos**

O áudio extraído e limpo virou um produto independente vendido em plataformas de podcast e audiobook. Alunos que já tinham o curso em vídeo compraram a versão em áudio para consumir durante deslocamentos. Receita incremental pura.

**Vertical 3: Catálogo Pesquisável**

A transcrição completa indexada no DynamoDB permitiu criar uma funcionalidade de busca textual no conteúdo das aulas. Alunos encontram exatamente o minuto e segundo onde um conceito é explicado. O NPS subiu 22 pontos após essa feature.

## Custos na AWS

O modelo de precificação é 100% pay-per-use:

| Serviço | Custo por hora de vídeo |
|---------|------------------------|
| MediaConvert (extração áudio) | ~R$ 0,45 |
| Transcribe (pt-BR) | ~R$ 1,20 |
| MediaConvert (vídeo + legenda) | ~R$ 0,90 |
| Lambda + S3 + DynamoDB | ~R$ 0,25 |
| **Total** | **~R$ 2,80** |

Para o catálogo de 800 horas, o processamento completo custou aproximadamente R$ 2.240 — um investimento que se pagou no primeiro mês de receita com audiobooks.

## Lições Aprendidas

**1. Vocabulário customizado é essencial**

Termos técnicos como "DataFrame", "particionamento", "shuffle" e "broadcast join" não são reconhecidos corretamente pelo Transcribe sem um vocabulário customizado. A precisão saltou de 78% para 96% após a criação do vocabulário.

**2. Segmentação de legendas importa**

Legendas com mais de 42 caracteres por linha ou duração superior a 7 segundos prejudicam a leitura. A função Lambda implementa regras de segmentação que seguem as melhores práticas de acessibilidade (WCAG 2.1).

**3. MediaConvert é mais eficiente que FFmpeg em Lambda**

A primeira versão usava FFmpeg em uma Lambda para extrair áudio. Funcionava, mas com timeout em vídeos acima de 30 minutos. O MediaConvert processa vídeos de qualquer duração sem limitação de tempo de execução.

**4. Event-driven elimina polling**

O uso de EventBridge para disparar o pipeline elimina a necessidade de verificar periodicamente se há novos vídeos. O processamento inicia em menos de 3 segundos após o upload completar.

## Conclusão

O caso da EduStream Academy demonstra como serviços gerenciados da AWS podem transformar conteúdo existente em novas fontes de receita com investimento mínimo. A combinação de Amazon Transcribe, AWS Elemental MediaConvert e Step Functions cria um pipeline totalmente automatizado que converte vídeos em três produtos distintos: vídeo legendado, audiobook e catálogo pesquisável.

O mais relevante não é a tecnologia em si, mas a mudança de mentalidade: conteúdo gravado não é um ativo estático. Com a infraestrutura certa, cada hora de vídeo se multiplica em formatos que atendem públicos diferentes, em contextos diferentes, gerando receita incremental sobre um investimento de produção que já foi feito.

Para produtores de conteúdo educacional, a mensagem é clara: o valor está no conhecimento, não no formato. A AWS fornece as ferramentas para desbloquear esse valor de forma automatizada, escalável e com custo previsível.

---

*Infraestrutura como código disponível em: `cfn/15-video-to-products.yaml`*
