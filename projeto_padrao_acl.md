# 📂 ACL – Pasta PADRÃO

Local: `/samba/PROJETO/PADRÃO`

---

## ✅ O que foi feito
- Usuários **sara** e **fabio** receberam permissão total (rwx).
- Grupo **projeto_write** → somente leitura (r-x).
- Outros → sem acesso (chmod 750) ou leitura (chmod 755, se aplicado).
- Herança configurada: novas pastas/arquivos criados dentro de `PADRÃO` já nascem com essas permissões.

### Comandos aplicados
```bash
# Ajuste de dono/grupo e permissões base
chown -R root:projeto_write /samba/PROJETO/PADRÃO
chmod -R 750 /samba/PROJETO/PADRÃO   # ou 755 se quiser que "outros" leiam também

# Sara e Fabio com rwx em tudo
setfacl -R -m u:sara:rwx /samba/PROJETO/PADRÃO
setfacl -R -m u:fabio:rwx /samba/PROJETO/PADRÃO

# Herança (novos arquivos/pastas herdam)
setfacl -R -m d:u:sara:rwx /samba/PROJETO/PADRÃO
setfacl -R -m d:u:fabio:rwx /samba/PROJETO/PADRÃO
```

---

## 🔄 Como remover
Remover ACLs de sara e fabio (inclusive herança):
```bash
setfacl -x u:sara /samba/PROJETO/PADRÃO
setfacl -x u:fabio /samba/PROJETO/PADRÃO
setfacl -x d:u:sara /samba/PROJETO/PADRÃO
setfacl -x d:u:fabio /samba/PROJETO/PADRÃO
```

---

## 🔍 Verificação
Conferir ACL atuais:
```bash
getfacl /samba/PROJETO/PADRÃO
```
