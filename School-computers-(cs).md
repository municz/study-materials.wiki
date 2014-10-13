Na školních počítačích je nainstalovaných víc verzí Ruby. Používejte tu nejnovější. Verze se liší podle názvu spustitelných souborů:

`ruby, ruby1.9.1, ruby1.9.3`

`gem, gem1.9.1, gem1.9.3`

`...`

V .bashrc si můžete nastavit aliasy, abyste vždy spouštěli nejnovější Ruby:

`alias ruby='ruby1.9.3'`

`alias gem='gem1.9.3'`


Ve výchozím nastavení se nové gemy instalují do globálního adresáře, kam ale nemáte přístup. Instalovat nové gemy můžete pouze do svého uživatelského adresáře:

`gem install muj-super-gem --user-install`

Při instalaci gemů dostanete do počítače i spustitelné soubory (například `rails`, `bundler` a další). Abyste je mohli spouštět, musíte si je přidat do PATH. To se dělá opět tak, že na konec .bashrc přidáte tento řádek:

`PATH="$(ruby1.9.3 -rubygems -e 'puts Gem.user_dir')/bin:$PATH"`

Aby se vám nově upravený .bashrc načetl, otevřete nový terminál.

