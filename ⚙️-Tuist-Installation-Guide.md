# Tuist

<img src="https://github.com/user-attachments/assets/56f243ed-6b68-4687-8aff-9f8cc5e15143" width="200" />  

https://docs.tuist.dev/

## Step 1. mise 설치 및 버전확인

```bash
# mise 설치
$ curl https://mise.run | sh
# mise 특정 버전으로 설치 (Wade Version)
$ curl https://mise.run | MISE_VERSION=v2025.5.16 sh

# mise 버전확인
$ mise -v
```

## Step 2. mise 내 터미널에 활성화시키기 (대부분의 쉘은 zshrc일거임)

```bash
$ echo 'eval "$(~/.local/bin/mise activate bash)"' >> ~/.bashrc
$ echo 'eval "$(~/.local/bin/mise activate zsh)"' >> ~/.zshrc
```

(내 쉘이 어디 기반인지 확인하는 법)
```bash
$ echo $SHELL
```

## Step 3. Tuist 설치

```bash
$ mise install tuist            # Install the current version specified in .tool-versions/.mise.toml
$ mise install tuist@x.y.z      # Install a specific version number
$ mise install tuist@3          # Install a fuzzy version number
```

최신 버전 설치보다 보다 안정적인 4.43.2 버전으로 설치 권장

```bash
$ mise install tuist@4.43.2      # 4.43.2 버전의 Tuist설치
```

설치 이후 설치한 버전을 mise로 use를 통해 활성화한다

```bash
$ mise use tuist@x.y.z          # Use tuist-x.y.z in the current project
$ mise use tuist@latest         # Use the latest tuist in the current directory
$ mise use -g tuist@x.y.z       # Use tuist-x.y.z as the global default
$ mise use -g tuist@system      # Use the system's tuist as the global default
```

4.43.2 버전으로 설치했다면?

```bash
$ mise use tuist@4.43.2
```

## Step 4. 설치된 Tuist 버전 확인

```bash
$ tuist version
# 4.43.2
```

  
끝. 안 되는 부분이 있다면 @Wade 에게 알려주세요.
