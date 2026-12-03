# ☁️ Hospedagem Serverless na AWS com Amazon S3 (Static Website Hosting)

<div style="display: inline_block"><br>
 <img align="center" alt="AWS" height="30" width="40" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/amazonwebservices/amazonwebservices-original-wordmark.svg">


  <img align="center" alt="HTML5" height="30" width="40" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/html5/html5-original.svg">
 <img align="center" alt="CSS3" height="30" width="40" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/css3/css3-original.svg">
</div>



> Projeto prático desenvolvido durante a formação em **Fundamentos de Computação em Nuvem** da **Escola da Nuvem**, focado na hospedagem de uma página web estática utilizando armazenamento em nuvem escalável e políticas granulares de controle de acesso.

---

## 🎯 Objetivo do Projeto

Demonstrar na prática como provisionar, configurar permissões e publicar uma aplicação web estática de forma serverless utilizando o **Amazon S3**, sem a necessidade de gerenciar servidores virtuais (EC2).

---

## 🏗️ Arquitetura e Adaptação Técnica

```text
[ Usuário (HTTP) ] 
        │
        ▼
[ Amazon S3 (Static Website Hosting) ]
        │  (Controle de acesso via Bucket Policy: s3:GetObject)
        ▼
[ Arquivo Estático (index.html) ]
```

### 🔄 Desafio Enfrentado e Resolução de Problemas
Inicialmente, a arquitetura foi desenhada para utilizar o **Amazon CloudFront** na frente do S3 (com *Origin Access Control*). Porém, ao executar no ambiente de laboratório educacional (AWS Academy/Canvas), identifiquei que o serviço CloudFront possuía restrição de permissão (IAM/SCP) na conta sandbox.

**Solução aplicada:** Reestruturei o projeto para utilizar o recurso nativo **Static Website Hosting** do próprio Amazon S3, configurando o desbloqueio controlado de acesso público e aplicando uma **Bucket Policy** restrita exclusivamente à ação de leitura (`s3:GetObject`).

---

## 🚀 Passo a Passo da Implementação

1. **Provisionamento do Bucket S3:**
   * Criação do bucket com nome único global.
   * Upload do arquivo `index.html` na raiz do armazenamento.
2. **Configuração de Permissões (Segurança):**
   * Ajuste das configurações de *Block Public Access* para permitir acesso de leitura web.
   * Aplicação da seguinte **Bucket Policy** para garantir que os visitantes possam apenas visualizar os arquivos, sem permissão de escrita ou exclusão:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::SEU-BUCKET/*"
        }
    ]
}
```

3. **Ativação do Static Website Hosting:**
   * Habilitação da hospedagem estática na aba *Properties* do bucket, definindo `index.html` como documento principal (*Index document*) e disponibilizando a aplicação via *Bucket website endpoint*.

---

## 📸 Evidências do Ambiente (Laboratório AWS)

> *Nota: Como o projeto foi executado no ambiente de laboratório educacional (AWS Academy/Canvas), os recursos são encerrados automaticamente ao fim da sessão. As capturas abaixo comprovam o provisionamento e funcionamento da arquitetura.*

### 1. Aplicação no ar via S3 Website Endpoint
![Aplicação no ar](prints/site-s3.png.png)

### 2. Bucket Policy de Leitura Aplicada
![Bucket Policy S3](prints/s3-policy.png.png)

### 3. Static Website Hosting Ativado
![Static Website Hosting](prints/s3-properties.png.png)

---

## 🧠 Principais Aprendizados

* **Gerenciamento de Permissões (Bucket Policies):** Escrita e validação de políticas JSON para liberar acesso público apenas de leitura (`s3:GetObject`).
* **Troubleshooting na Nuvem:** Diagnóstico de erros de acesso (*403 Forbidden*) e roteamento de objetos (*404 NoSuchKey*), além da adaptação de arquitetura frente a restrições de políticas corporativas/educacionais (SCP).
* **Arquitetura Serverless:** Entrega de aplicações web estáticas com custo reduzido e zero gerenciamento de infraestrutura subjacente.

---

## 👨‍💻 Autor

Desenvolvido por **Andre Cosmos**  
🔗 [Acesse meu Portfólio Completo] (https://portfolio-react-henna-beta.vercel.app/) | 💼 [LinkedIn](https://www.linkedin.com/in/andre-cosmos/)
"# aws-s3" 
