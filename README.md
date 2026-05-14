# Git cheat sheet

Hoja de ayuda con comandos de git que cualquier desarrollador probria necesitar

- [Inizializar repositorio](#inizializar-repositorio)
- [Ver cambios en working tree](#ver-cambios-en-working-tree)
- [Agregar cambios a staging area](#agregar-cambios-a-staging-area)
- [Etiquetar cambios con commit](#etiquetar-cambios-con-commit)
- [Actualizar repositorio](#actualizar-repositorio)
- [Branches](#branches)

## Inizializar repositorio

```bash
git init
```

> Si no quieres estar cambiando el nombre del repositorio de master a main cada vez que inicies un nuevo repositorio cambialo en configuracion global con `git config --global init.defaultbranch main`

Crea repositorio sin el working tree

```bash
git init --bare
```

Configurar espacio de trabajo

```bash
git config user.email usuario@mail.com
git config user.name usuario
```

Ver lo configurado

```bash
git config --list
git config --list --global
```

## Ver cambios en working tree

```bash
git status
```

## Agregar cambios a staging area

```bash
git add path/to/file
```

```bash
git add -A
```

## Etiquetar cambios con commit

```bash
git commit -m "Some text to describe changes/features"
```

## Actualizar repositorio

```bash
git pull
```

```bash
git push
git push origin main
git push -u origin main
```

## Branches

Lista toda las ramas

```bash
git branch -a
```

Crear nuevo branch

```bash
git branch -c feature-branch
```

Elimina rama

```bash
git branch -r feature-branch
```

Cambia de rama

```bash
git switch feature-branch
```

```bash
git branch -M main
```
