    #Instalador de Canvas LMS para Debian y Ubuntu
    #!/bin/bash
    #############################################################################
    #
    ## @file install_canvas.sh
    ## @author Juan Fernando Villa
    ## @section DESCRIPTION Un Script en BASH para automatizar la instalación
    ## configuración del LMS Canvas en su sistema local
    ## @section LICENSE GPL
    #
    #################
    # Documentación #
    #################
    #
    ## Este Script Automatiza la instalación Global de Canvas-LMS:
    ## Canvas (https://github.com/instructure/canvas-lms.git)
    ## En su sistem local.
    #
    #################
    # Probado en    #
    #################
    #
    ## Ubuntu 14.04
    #
    #################
    # Advertencia   #
    #################
    #
    ## Todos los paquetes a instalar serán de 64 bits
    #
    #################
    # Previo        #
    #################
    #
    ## Para correr este Script dirijase a el directorio donde esta situado
    ## y ejecute los siguientes comandos en la terminal:
    ## chmod +x install_canvas.sh
    ## ./install_canvas.sh
    #
    ###############################################################################
    #
    #
    #########################################
    # Enbelleciendo los comandos print/echo #
    #########################################
    #
    SELF_NAME=$(basename $0)
    #
    ## Muestra los warning/error $MESSAGE en color rojo
    #
    ## Ejemplo: Puedes usar la conveción del color rojo para los mensajes de [E]rror
    red_message() {
    echo -e "\e[1;31m[E] $SELF_NAME: $MESSAGE\e[0m"
    }
    
    #
    ## Muestra los success/info $MESSAGE en color verde
    #
    ## Ejemplo: Puedes usar la conveción del color verde para los mensajes de [S]uccess
    green_message() {
    echo -e "\e[1;32m[S] $SELF_NAME: $MESSAGE\e[0m"
    }
    
    ## Muestra los $MESSAGE en color Azul
    #
    ## Ejemplo: Puedes usar la conveción del color azul para los mensajes de  [I]nformación
    blue_message() {
    echo -e "\e[1;34m[I] $SELF_NAME: $MESSAGE\e[0m"
    }
    
    simple_blue_message() {
    echo -e "\e[1;34m$MESSAGE\e[0m"
    }
    
    ## Muestra los $MESSAGE en color cyan
    #
    ## Ejemplo: Puedes usar la conveción del color cyan para los mensajes de  [C]ambio
    ## Esto es espacial para cuando se pasa de una actividad a otra que requieren especial atención por parte del usuario
    ## (Especialmente cuando el usuario necesita teclear algo para continuar)
    cyan_message() {
    echo -e "\e[1;36m[C] $SELF_NAME: $MESSAGE\e[0m"
    }
    
    MESSAGE="Actualizando los Locales en el Sistema" ; blue_message
    MESSAGE="Exportando los Locales en el Sistema" ; simple_blue_message
    export LANGUAGE=es_ES.UTF-8 && export LANG=es_ES.UTF-8
    locale-gen es_ES.UTF-8
    MESSAGE="Reasignación de los Locales en el Sistema" ; simple_blue_message
    sudo dpkg-reconfigure locales
    sudo locale-gen
    MESSAGE="Instalando aplicaciones base" ; blue_message
    sudo apt-get -y install build-essential linux-headers-`uname -r`
    MESSAGE="Instalando aplicaciones de sistema" ; blue_message
    sudo apt-get -y install lm-sensors hddtemp aptitude screen yum sed ntp htop mtools ncdu fail2ban
    MESSAGE="Instalando aplicación apache" ; blue_message
    sudo apt-get -y install apache2 apache2-utils apache2 apache2-threaded-dev
    MESSAGE="Instalando aplicación PHP Versión 5" ; blue_message
    sudo apt-get -y install php5 php5-dev php5-memcached php-xml-parser php5-intl php5-pgsql php5-apcu php5-mysql php5-mcrypt php5-xmlrpc php5-gd php5-geoip php5-imagick php5-sqlite php5-oauth php5-json php5-curl php5-imap php5-cli
    MESSAGE="Instalando aplicaciones de compresión en el sistema" ; blue_message
    sudo apt-get -y install pydf p7zip-full p7zip-rar rar unrar zip p7zip mc mcrypt iftop unzip unace arj cabextract gzip
    MESSAGE="Instalando aplicación de Python" ; blue_message
    sudo apt-get -y install curl python python-software-properties
    MESSAGE="Instalando aplicaciones de manipulación de graficos y texto" ; blue_message
    sudo apt-get -y install gettext abiword imagemagick ghostscript
    MESSAGE="Instalando aplicaciones de administración de versiones" ; blue_message
    sudo apt-get -y install git git-core svnkit csvtool
    MESSAGE="Instalando aplicaciones de servidor y administración de servidores" ; blue_message
    sudo apt-get -y install mysql-server postgresql
    MESSAGE="Instalando aplicaciones de administración de base de datos via web" ; blue_message
    MESSAGE="Favor facilitar los parametros correctos que se vayan solicitando" ; cyan_message
    sudo apt-get -y install phpmyadmin pgadmin3
    MESSAGE="Instalando aplicación JAVA" ; blue_message
    sudo apt-get -y install openjdk-7-jdk openjdk-7-jre openjdk-7-jre-headless
    MESSAGE="Instalando Librerias de aplicaciones" ; blue_message
    sudo apt-get -y install libssl-dev libcurl4-gnutls-dev libexpat1-dev libicu52 libopts25 libpq5 libapr1-dev libaprutil1-dev zlib1g-dev libxml2-dev libxslt1-dev libsqlite3-dev libmysqlclient-dev libhttpclient-ruby libxmlsec1-dev davfs2 poppler-utils
    MESSAGE="Reconfigurando el acceso en WebDAV" ; blue_message
    MESSAGE="Favor facilitar los parametros correctos que se vayan solicitando" ; cyan_message
    sudo dpkg-reconfigure davfs2
    MESSAGE="Copia de seguridad Phpmyadmin" ; blue_message
    sudo cp -p /etc/phpmyadmin/apache.conf /etc/phpmyadmin/apache.conf.orig.`date +%F`
    MESSAGE="Actualizando el sistema" ; blue_message
    sudo apt-get --assume-yes update
    sudo apt-get --assume-yes upgrade
    sudo apt-get --assume-yes dist-upgrade
    MESSAGE="Activando modulo rewrite en apache" ; blue_message
    sudo a2enmod rewrite
    MESSAGE="Activando modulo mcrypt para PHP5 en apache" ; blue_message
    sudo php5enmod mcrypt
    MESSAGE="Reiniciando servicio de Apache" ; blue_message
    sudo service apache2 restart
    MESSAGE="Instalando repositorio de NodeJS" ; blue_message
    sudo add-apt-repository -y ppa:chris-lea/node.js
    MESSAGE="Instalando repositorio de Motor Ruby" ; blue_message
    sudo apt-add-repository -y ppa:brightbox/ruby-ng
    MESSAGE="Instalando repositorio de Servidor Redis" ; blue_message
    sudo add-apt-repository -y ppa:chris-lea/redis-server
    MESSAGE="Actualizando el sistema" ; blue_message
    sudo apt-get --assume-yes update
    MESSAGE="Reiniciando servicio de Apache" ; blue_message
    sudo service apache2 restart
    MESSAGE="Realizando directorio de instalación de SSL" ; blue_message
    sudo mkdir /etc/apache2/ssl/
    MESSAGE="Realizando instalación de SSL" ; blue_message
    MESSAGE="Favor facilitar los parametros correctos que se vayan solicitando" ; cyan_message
    sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/apache2/ssl/apache.key -out /etc/apache2/ssl/apache.crt
    MESSAGE="Activando modulo SSL en apache" ; blue_message
    sudo a2enmod ssl
    MESSAGE="Activando sitio por defecto para SSL en apache" ; blue_message
    sudo a2ensite default-ssl
    MESSAGE="Reiniciando servicio de Apache" ; blue_message
    sudo service apache2 restart
    #
    ##################################################################
    # Sistema base instalado continuamos con la instalacion de CANVAS#
    ##################################################################
    #
    #
    MESSAGE="Actualizemos los archivos del sistema" ; blue_message
    sudo updatedb
    #
    MESSAGE="Verifiquemos que la instalación de apache se hayan realizado correctamente" ; blue_message
    sudo apache2ctl configtest && sudo apache2ctl graceful
    #
    MESSAGE="Realizar descarga desde GitHub de Canvas" ; blue_message
    cd /opt
    sudo adduser --disabled-password --gecos canvas canvasuser
    sudo git clone https://github.com/instructure/canvas-lms.git canvas
    git branch --set-upstream stable origin/stable
    MESSAGE="Realizar instalación de entorno para Canvas" ; cyan_message
    cd /opt/canvas
    #
    MESSAGE="Instalando aplicación Ruby y Modulo passenger" ; blue_message
    sudo apt-get -y install ruby1.9.1 ruby1.9.1-dev irb1.9.1 rake g++
    #
    MESSAGE="Instalando aplicaciones NodeJS y Servidor Redis" ; blue_message
    sudo apt-get -f install
    sudo apt-get -y install nodejs
    sudo apt-get -y install redis-server
    #
    MESSAGE="Realizando instalación de Bundler y el sistema de Gemas" ; blue_message
    export GEM_HOME=~/gems script/console && sudo gem install bundler -v 1.5.3 && npm -v && sudo npm install --unsafe-perm && bundle install --path vendor/bundle --without=sqlite mysql
    #&& sudo env REALLY_GEM_UPDATE_SYSTEM=1 gem update --system 1.8.25
    #
    MESSAGE="Configurando Base de Datos Postgres de Canvas en modo producción" ; cyan_message
    sudo -u postgres createuser canvasuser --no-createdb --no-superuser --no-createrole --pwprompt && sudo -u postgres createdb canvas_production --owner=canvasuser && sudo -u postgres createdb canvas_queue_production --owner=canvasuser
    #
    MESSAGE="Generando archivos de Canvas en modo producción" ; cyan_message
    for config in amazon_s3 database delayed_jobs domain file_store outgoing_mail security external_migration; do cp config/$config.yml.example config/$config.yml; done
    cd /opt/canvas/config
    MESSAGE="Generando Base de datos para Canvas en modo producción" ; cyan_message
    cat >database.yml<<EOF
    production:
      adapter: postgresql
      encoding: utf8
      database: canvas_production
      host: localhost
      username: canvasuser
      password: password
      timeout: 5000
      queue:
        adapter: postgresql
        encoding: utf8
        database: canvas_queue_production
        host: localhost
        username: canvasuser
        password:password
        timeout: 5000
    EOF
    #
    MESSAGE="Generando archivo de email saliente" ; cyan_message
    cat >outgoing_mail.yml<<EOF
    production:
      tls: false
      enable_starttls_auto: false
      address: "mail.mysite.com"
      port: "25"
      user_name: "ENVIAR"
      password: "contraseña"
      authentication: "plain" # plain, login, or cram_md5
      domain: "localhost.com.co"
      outgoing_address: "webmaster@localhost.com.co"
      default_name: "Your DIGITAL UNIVERSITY"
    
    multiple_inboxes:
      address: "mail.mysite.com"
      port: "25"
      user_name: "ENVIAR"
      password: "CONTRASEÑA"
      authentication: "plain"
      domain: "localhost.com.co"
      outgoing_address: "webmaster@localhost.com.co"
      default_name: "User Academy"
     reply_to_addresses:
      - "user1@localhost.com.co"
      - "user2@localhost.com.co"
    EOF
    #
    MESSAGE="Configurando almacenamiento de dominio" ; cyan_message
    cat >domain.yml<<EOF
    production:
    domain: 192.168.10.100
    ssl: true
    EOF
    #
    MESSAGE="Configurando almacenamiento de Cache" ; blue_message
    cat >cache_store.yml<<EOF
    production:
      servers:
      - localhost
    EOF
    #
    MESSAGE="Configurando Redis" ; blue_message
    cat >redis.yml<<EOF
    production:
    servers:
    - redis://localhost
    EOF
    #
    MESSAGE="Configurando Redis" ; blue_message
    cat >security.yml<<EOF
    production:
      encryption_key: facdd3a131ddd8988b14f6e4e01039c93cfa0160
    EOF
    #
    MESSAGE="Ejecutemos el comando para inicialización de Canvas en modo producción" ; blue_message
    cd /opt/canvas
    RAILS_ENV=production bundle exec rake CANVAS_LMS_ADMIN_EMAIL=\"webmaster@localhost.com.co\" CANVAS_LMS_ADMIN_PASSWORD=\"password\" CANVAS_LMS_ACCOUNT_NAME=\"YOURDIGITAL\" CANVAS_LMS_STATS_COLLECTION=2 db:initial_setup --trace
    sudo bundle exec rake canvas:compile_assets --trace
    #
    MESSAGE="ahora daremos permisos seguros a la configuración de canvas" ; blue_message
    cd /opt/canvas
    sudo mkdir -p log tmp/pids tmp/files tmp/attachment_fu public/assets public/stylesheets/compiled
    sudo touch Gemfile.lock
    sudo chown -R canvasuser config/environment.rb log tmp public/assets public/stylesheets/compiled Gemfile.lock config.ru
    sudo chown canvasuser config/*.yml
    sudo chmod 775 config/*.yml
    #
    MESSAGE="realizando instalación de la aplicación QTI Migration Tool" ; blue_message
    cd /opt/canvas/vendor
    git clone https://github.com/instructure/QTIMigrationTool.git QTIMigrationTool
    cd QTIMigrationTool/
    chmod +x migrate.py
    chmod -R 775 /opt/canvas/vendor/QTIMigrationTool/
    chown -R canvasuser /opt/canvas/vendor/QTIMigrationTool/
    #
    MESSAGE="Se ha realizado la instalación de QTI Migration Tool puede ejecutarla con el comando ./migrate.py" ; cyan_message
    #
    MESSAGE="Ahora agregaremos Canvas a Apache" ; cyan_message
    #
    cd /etc/apache2/sites-available
    cat >canvas.conf<<EOF
    <VirtualHost *:80>
      ServerName 192.168.10.100
      ServerAlias 192.168.10.100
      ServerAdmin webmaster@localhost.com.co
      DocumentRoot /opt/canvas/public
      RewriteEngine On
      RewriteCond %{HTTP:X-Forwarded-Proto} !=https
      RewriteCond %{REQUEST_URI} !^/health_check
      RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI} [L]
      ErrorLog /var/log/apache2/canvas_errors.log
      LogLevel warn
      CustomLog /var/log/apache2/canvas_access.log combined
      SetEnv RAILS_ENV production
      <Directory /opt/canvas/public>
      PassengerStartTimeout 200
        Require all granted
        Allow from all
        Options -MultiViews
      </Directory>
    </VirtualHost>
    <VirtualHost *:443>
      ServerName 192.168.10.100
      ServerAlias 192.168.10.100
      ServerAdmin webmaster@localhost.com.co
      DocumentRoot /opt/canvas/public
      ErrorLog /var/log/apache2/canvas_errors.log
      LogLevel warn
      CustomLog /var/log/apache2/canvas_ssl_access.log combined
      SSLEngine on
      BrowserMatch "MSIE [2-6]" nokeepalive ssl-unclean-shutdown downgrade-1.0 force-response-1.0
      BrowserMatch "MSIE [17-9]" ssl-unclean-shutdown
      SSLCertificateFile /etc/ssl/certs/ssl-cert-snakeoil.pem
      SSLCertificateKeyFile /etc/ssl/private/ssl-cert-snakeoil.key
      SetEnv RAILS_ENV production
      <Directory /opt/canvas/public>
       PassengerStartTimeout 200
        Require all granted
        Allow from all
        Options -MultiViews
      </Directory>
    </VirtualHost>
    
    EOF
    #
    MESSAGE="Inciiando la Activación de la Aplicación Canvas en Apache y el Modulo Passenger." ; blue_message
    #
    MESSAGE="Activación de Passenger y Ruby en Apache" ; cyan_message
    cd /opt/canvas/
    sudo apt-get -y install libapache2-mod-passenger apache2
    #
    MESSAGE="Realizando instalación de passenger" ; blue_message
    sudo gem install passenger && sudo passenger-install-apache2-module
    #/usr/bin/ruby1.9.1 /usr/lib/ruby/gems/1.9.1/gems/passenger-4.0.44/bin/passenger-install-apache2-module --apxs2-path='/usr/bin/apxs'
    MESSAGE="Generando archivos passenger" ; blue_message
    cd /etc/apache2/mods-available/
    MESSAGE="Generando archivo passenger.load" ; cyan_message
    cat >passenger.load<<EOF
    LoadModule passenger_module /usr/lib/ruby/gems/1.9.1/gems/passenger-4.0.45/buildout/apache2/mod_passenger.so
         PassengerRoot /usr/lib/ruby/gems/1.9.1/gems/passenger-4.0.45
         PassengerDefaultRuby /usr/bin/ruby1.9.1
    EOF
    MESSAGE="Generando archivo passenger.conf" ; cyan_message
    cat >passenger.conf<<EOF
       LoadModule passenger_module /usr/lib/ruby/gems/1.9.1/gems/passenger-4.0.45/buildout/apache2/mod_passenger.so
       <IfModule mod_passenger.c>
         PassengerRoot /usr/lib/ruby/gems/1.9.1/gems/passenger-4.0.45
         PassengerDefaultRuby /usr/bin/ruby1.9.1
       </IfModule>
    EOF
    #
    MESSAGE="Activando Passanger como modulo y canvas como sitio." ; blue_message
    sudo unlink /etc/apache2/sites-enabled/default-ssl.conf && sudo unlink /etc/apache2/sites-enabled/000-default.conf && sudo a2enmod passenger && sudo a2enmod rewrite && sudo a2ensite canvas
    #
    MESSAGE="Generamos el Alias para reinciar canvas." ; blue_message
    ln -s /opt/canvas/script/canvas_init /etc/init.d/canvas_init
    #
    MESSAGE="Añadimos CANVAS al inicio del sistema." ; blue_message
    update-rc.d canvas_init defaults
    #
    MESSAGE="iniciamos CANVAS" ; blue_message
    /etc/init.d/canvas_init start
    #
    MESSAGE="Configuramos un Script para reiniciar Canvas y los servicios que dependen de el: canvas-restart" ; blue_message
    sudo sh -c "echo '#bin/sh \n /etc/init.d/canvas_init restart \n /etc/init.d/apache2 restart \n /etc/init.d/redis-server restart \n /etc/init.d/postgresql restart' >> /opt/canvas/script/canvas-restart"
    cd /opt/canvas/script
    chmod +x canvas-restart
    cp canvas-restart /usr/bin/
    #
    MESSAGE="Probemos a iniciar el servicio de Reinicio completo de CANVAS" ; blue_message
    canvas-restart
    #
    MESSAGE="Realizemos algunas mejoras de performance" ; blue_message
    
    #
    MESSAGE="Regresamos a nuestro directorio" ; blue_message
    cd $HOME
    #
    MESSAGE="Verifiquemos que todo este bien y actualizemos archivos" ; blue_message
    #sudo psql canvas_queue_production -c "select last_error from delayed_jobs order by updated_at desc limit 1;" && sudo psql canvas_production -c "select message, backtrace from error_reports order by id desc limit 1;"
    sudo updatedb
    #
    MESSAGE="Si todo salio bien, entonces dirijase a la dirección ip de esta maquina y abra con su navegador el sitio:" ; simple_blue_message
    ip addr show eth0 | grep inet | awk '{ print $2; }' | sed 's/\/.*$//'
    #
    MESSAGE=" https://miip" ; simple_blue_message
    #
    MESSAGE="Hemos terminado!" ; green_message
    #ENV['RAILS_ENV']||="production"
    #poner en la parte superior del codigo: config/environment.rb
    # Editar app/controllers/application_controller.rb y deshabilitar
    # protect_from_forgery by commenting that line      nano app/controllers/application_controller.rb      # - protect_from_forgery      +#  protect_from_forgery