# 📂 ACL – Pasta ARQUIVOS

Local: `/samba/BackupDIARQ/ARQUIVOS`

---

## ✅ O que foi feito
- Usuária **jackeline** recebeu permissão total (rwx).
- Grupo **backupdiarq** → somente leitura (r-x).
- Outros → sem acesso.
- Herança configurada: novos pastas/arquivos criados dentro de `ARQUIVOS` já nascem com essas permissões.

### Comandos aplicados
```bash
# Jackeline com rwx em tudo
setfacl -R -m u:jackeline:rwx /samba/BackupDIARQ/ARQUIVOS

# Herança (novos arquivos/pastas herdam)
setfacl -R -m d:u:jackeline:rwx /samba/BackupDIARQ/ARQUIVOS
```

---

## 🔄 Como remover
Remover ACL de jackeline (inclusive herança):
```bash
setfacl -x u:jackeline /samba/BackupDIARQ/ARQUIVOS
setfacl -x d:u:jackeline /samba/BackupDIARQ/ARQUIVOS
```

---

## 🔍 Verificação
Conferir ACL atuais:
```bash
getfacl /samba/BackupDIARQ/ARQUIVOS
```
