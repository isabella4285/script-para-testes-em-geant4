cat > ~/g4run.sh << 'EOF'
#!/bin/bash
# Uso: ~/g4run.sh NOME_DO_EXEMPLO   (ex.: B1, B3a, B4a, B5)
G4SRC=$HOME/geant4/geant4-v11.3.2/examples
G4INST=$HOME/geant4/geant4-v11.3.2-install
WORK=$HOME/work

NOME=$1
if [ -z "$NOME" ]; then echo "Uso: g4run.sh NOME_DO_EXEMPLO"; exit 1; fi

source "$G4INST/bin/geant4.sh"
export XDG_SESSION_TYPE=x11   # evita tela preta/transparente

mkdir -p "$WORK"

if [ ! -f "$WORK/$NOME/CMakeLists.txt" ]; then
  ORIGEM=""
  for d in $(find "$G4SRC" -type d -name "$NOME"); do
    if [ -f "$d/CMakeLists.txt" ]; then ORIGEM=$d; break; fi
  done

  if [ -z "$ORIGEM" ]; then
    GRUPO=$(find "$G4SRC" -type d -name "$NOME" | head -n 1)
    if [ -n "$GRUPO" ]; then
      echo "$NOME é uma pasta agrupadora. Escolha uma destas:"
      ls "$GRUPO"
    else
      echo "Exemplo $NOME não encontrado"
    fi
    exit 1
  fi

  cp -r "$ORIGEM" "$WORK/$NOME"
fi

mkdir -p "$WORK/$NOME-build"
cd "$WORK/$NOME-build" || exit 1
if [ ! -f Makefile ]; then
  cmake -DCMAKE_PREFIX_PATH="$G4INST" "$WORK/$NOME" || exit 1
fi

make -j4 || exit 1

EXE=$(find . -maxdepth 1 -type f -executable ! -name "*.sh" ! -name "*.cmake" | head -n 1)
if [ -z "$EXE" ]; then echo "Executável não encontrado"; exit 1; fi
"$EXE"
EOF
chmod +x ~/g4run.sh
