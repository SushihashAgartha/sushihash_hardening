# sushihash.hardening (Debian 13)

    unzip sushihash.hardening.zip
    ansible-galaxy collection install ./sushihash.hardening
    ansible-playbook -i inventaire sushihash.hardening.site

Avant exécution : le groupe `ssh-users` doit contenir vos comptes (dont celui
d'Ansible), avec leurs clés. Ajoutez l'IP du contrôleur à `fail2ban_ignoreip`.
