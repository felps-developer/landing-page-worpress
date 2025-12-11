# Landing Page TaskFlow - WordPress

Landing page funcional desenvolvida em WordPress para apresentar o TaskFlow, sistema de gerenciamento de tarefas.

## 📋 Características

- ✅ Layout responsivo
- ✅ SEO básico configurado
- ✅ Formulário de contato integrado
- ✅ Seções: Hero, Benefícios, Conteúdo e CTA
- ✅ Design moderno e profissional

## 🎨 Tema Escolhido

### Assembler (site-export)

O tema **Assembler** foi escolhido para esta landing page por ser um tema moderno e minimalista, focado em performance e flexibilidade. Desenvolvido especificamente para trabalhar com o editor de blocos Gutenberg do WordPress, oferece:

- **Arquitetura baseada em blocos**: Permite criar layouts complexos usando apenas o editor nativo do WordPress (Gutenberg), sem necessidade de page builders externos
- **Performance otimizada**: Tema leve e rápido, sem dependências desnecessárias
- **Customização via theme.json**: Configuração moderna usando arquivos JSON, seguindo as melhores práticas do WordPress
- **Templates customizáveis**: Sistema de templates baseado em HTML que permite controle total sobre a estrutura da página
- **Design system integrado**: Suporte nativo a estilos, cores e tipografia configuráveis

Para esta landing page, foi criado um template customizado (`template-landing-page.html`) que utiliza blocos Gutenberg para estruturar todo o conteúdo, garantindo máxima compatibilidade e facilidade de manutenção.

## 🔌 Plugins Utilizados

**Nenhum plugin adicional foi necessário** para o funcionamento da landing page. Todo o desenvolvimento foi realizado utilizando:

- **Editor de Blocos Gutenberg (nativo)**: Para construção da estrutura e layout da página
- **WordPress Core**: Funcionalidades nativas do WordPress para formulários e conteúdo

### Funcionalidades Customizadas

Foi desenvolvido um **shortcode customizado** (`[taskflow_contact_form]`) diretamente no arquivo `functions.php` do tema para processar o formulário de contato. Esta solução:

- Não requer plugins externos
- Mantém o código limpo e performático
- Facilita a manutenção futura
- Utiliza as funções nativas do WordPress (`wp_mail`) para envio de emails

### Plugins Instalados (não utilizados na landing)

Os seguintes plugins estão instalados no WordPress, mas **não são utilizados** na landing page:

- **Akismet**: Plugin de proteção contra spam (instalado por padrão)
- **WordPress Importer**: Plugin para importação de conteúdo (instalado por padrão)

## 🚀 Deploy em Hospedagem da Agência

### Pré-requisitos

- Servidor com PHP 7.4 ou superior
- MySQL 5.7 ou superior (ou MariaDB 10.3+)
- Apache ou Nginx com mod_rewrite habilitado
- Acesso via FTP/SFTP ou SSH ao servidor
- Acesso ao phpMyAdmin ou cliente MySQL

### Passo a Passo

#### 1. Preparação Local

```bash
# Exportar banco de dados do ambiente local
# Via phpMyAdmin: Selecionar banco "wordpress" > Exportar > SQL
```

#### 2. Upload dos Arquivos

**Opção A - Via FTP/SFTP:**
- Conectar ao servidor via FileZilla ou cliente similar
- Navegar até `public_html/` (ou `www/` ou `htdocs/`)
- Fazer upload de todos os arquivos do WordPress
- Manter a estrutura de pastas intacta

**Opção B - Via SSH:**
```bash
# Compactar localmente
tar -czf wordpress-site.tar.gz wordpress/

# Transferir para servidor
scp wordpress-site.tar.gz usuario@servidor:/caminho/destino/

# No servidor, extrair
ssh usuario@servidor
cd /caminho/destino/
tar -xzf wordpress-site.tar.gz
```

#### 3. Configuração do Banco de Dados

1. **Criar banco de dados no servidor:**
   - Acessar painel de controle (cPanel, Plesk, etc.)
   - Criar novo banco de dados MySQL
   - Anotar: nome do banco, usuário, senha e host

2. **Importar banco de dados:**
   - Acessar phpMyAdmin do servidor
   - Selecionar o banco criado
   - Importar o arquivo SQL exportado localmente

#### 4. Configurar wp-config.php

Editar o arquivo `wp-config.php` no servidor:

```php
define( 'DB_NAME', 'nome_do_banco_no_servidor' );
define( 'DB_USER', 'usuario_do_banco' );
define( 'DB_PASSWORD', 'senha_do_banco' );
define( 'DB_HOST', 'localhost' ); // ou IP do servidor MySQL
```

#### 5. Atualizar URLs no Banco de Dados

**Método 1 - Via Plugin (Recomendado):**
1. Instalar plugin "Better Search Replace"
2. Ir em: Ferramentas > Better Search Replace
3. Buscar: `http://localhost:8080/wordpress`
4. Substituir: `https://seudominio.com.br`
5. Executar

**Método 2 - Via SQL direto:**
```sql
UPDATE wp_options SET option_value = 'https://seudominio.com.br' WHERE option_name = 'siteurl';
UPDATE wp_options SET option_value = 'https://seudominio.com.br' WHERE option_name = 'home';
UPDATE wp_posts SET post_content = REPLACE(post_content, 'http://localhost:8080/wordpress', 'https://seudominio.com.br');
UPDATE wp_postmeta SET meta_value = REPLACE(meta_value, 'http://localhost:8080/wordpress', 'https://seudominio.com.br');
```

#### 6. Configurar Permissões

```bash
# Via SSH
find /caminho/wordpress/ -type d -exec chmod 755 {} \;
find /caminho/wordpress/ -type f -exec chmod 644 {} \;
chmod 600 wp-config.php
```

#### 7. Configurar .htaccess

Verificar se o arquivo `.htaccess` está presente e com conteúdo correto:

```apache
# BEGIN WordPress
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
RewriteBase /
RewriteRule ^index\.php$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.php [L]
</IfModule>
# END WordPress
```

#### 8. Configurar SSL (HTTPS)

Se o servidor tiver certificado SSL:
1. Forçar HTTPS no `.htaccess`:
```apache
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
```

2. Atualizar URLs no WordPress:
   - Configurações > Geral
   - Alterar URLs para `https://`

#### 9. Testar Funcionalidades

- ✅ Acessar a landing page: `https://seudominio.com.br/taskflow-landing-page/`
- ✅ Testar formulário de contato
- ✅ Verificar responsividade em diferentes dispositivos
- ✅ Testar links e navegação

### Configurações Adicionais Recomendadas

1. **Configurar email do servidor:**
   - Verificar se `wp_mail()` está funcionando
   - Configurar SMTP se necessário (plugin WP Mail SMTP)

2. **Otimizações de Performance:**
   - Instalar plugin de cache (WP Super Cache, W3 Total Cache)
   - Otimizar imagens (Smush, EWWW Image Optimizer)
   - Configurar CDN se disponível

3. **Segurança:**
   - Alterar prefixo das tabelas do banco (se não for `wp_`)
   - Instalar plugin de segurança (Wordfence, Sucuri)
   - Configurar backups automáticos

4. **SEO:**
   - Instalar plugin SEO (Yoast SEO, Rank Math)
   - Configurar sitemap XML
   - Verificar meta tags e Open Graph

### Estrutura de Arquivos Importante

```
wordpress/
├── wp-content/
│   └── themes/
│       └── site-export/
│           ├── templates/
│           │   └── template-landing-page.html  ← Template da landing
│           ├── parts/
│           │   ├── header.html                 ← Cabeçalho
│           │   └── footer.html                 ← Rodapé
│           └── functions.php                   ← Formulário de contato
├── wp-config.php                                ← Configurações
└── .htaccess                                    ← Regras do servidor
```

## 📝 Notas Importantes

- A página "taskflow-landing-page" está armazenada no **banco de dados**, não apenas nos arquivos
- É **essencial** exportar e importar o banco de dados para ter o site completo
- As URLs devem ser atualizadas após o deploy para evitar problemas de redirecionamento
- O formulário de contato utiliza `wp_mail()` do WordPress, que requer configuração de email no servidor

## 🔗 Links Úteis

- [Documentação do WordPress](https://wordpress.org/support/)
- [Documentação do Gutenberg](https://wordpress.org/gutenberg/)
- [Guia de Migração WordPress](https://wordpress.org/support/article/moving-wordpress/)

---

**Desenvolvido para:** Projeto TaskFlow  
**Tecnologias:** WordPress, Gutenberg, PHP, MySQL  
**Data:** 2025

