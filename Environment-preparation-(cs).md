# Postup instalace

* nainstalujte si openssl
  * ubuntu: `sudo apt-get install openssl`
  * OS X: `brew install openssl`
  * windows: google it! :)
* nejdrive git
  * Ubuntu a derivaty: `sudo apt-get install git`
  * os x: `brew install git`
  * windows: google it! :)
* pak rbenv (volitelne, muzete vyuzivat systemove ruby, vyzadujeme ale verzi >= 1.9.3)
  * pokud instalujete systemovy balik (apt-get install rbenv) musite si rucne pridat inicializaci rbenvu do sveho rc (~/.bashrc nebo ~/.zshrc) souboru `eval "$(rbenv init -)"`, pripadne stejny prikaz spustit v bezicim shellu
  * doinstalujte si i balicky ruby-build, autoconf, bison, build-essential
  * prikaz `ruby-build --definitions` vam vypise dostupne verze, neinstalujte nic s koncici -dev nebo -rcX. Pokud byste chteli novejsi verze ruby nez jsou ve vypisu, vygooglete si jak aktualizovat seznam v ruby-build
  * pak staci `rbenv install VERZE`
  * `rbenv global VERZE`
* nainstalujeme bundler - balickovaci system (pri pouzivani systemoveho ruby potrebujete prava roota, pokud pouzivate ruby z rbenv-u, muzete instalovat i bez sudo
  * `gem install bundler`
* nainstalujeme pry - takove lepsi irb
  * `gem install pry`
* nainstalujeme railsy
  * `gem install rails` (kdyz se to nepodari, zeptame se google)
  * tu a tam railsy potrebuji vyuzit javascript runtime, pro to si pro jistotu nainstalujte nodejs.org
  * `apt-get install nodejs` nebo podobne podle vasi distribuce
* zkusime si pry
  * pokud pouzivate ruby z rbenv, po instalaci pry nezapomente na `rbenv rehash` jinak se prikaz `pry` nenajde
  * v terminalu: `pry`
vyzkousejte si nejake zakladni operace v ruby, napr. 
    * `1+1`
    * `'ruby is awesome'.upcase`
    * `(1..10).to_a`
    * z terminalu vyskocite pomoci CTRL+D (pokud na radku nic neni) nebo prikazem exit
* zkusime vytvorit novou railsi appku
  * pokud pouzivate ruby z rbenv, pred spustenim rails nezapomente na `rbenv rehash` jinak se prikaz `rails` nenajde
  * `rails new nazev_projektu`
  * `cd nazev_projekty`
  * `bundle exec rails s` - spusti server na localhost:3000, zkuste si to v prohlizeci, meli byste videt uvodni stranku railsu, pokud ne, je neco spatne :)
