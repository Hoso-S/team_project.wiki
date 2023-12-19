* Sprint0（環境構築作業）
  * 12/15
    * 技術選定
      * Frontend
        * JavaScript
        * React
        * MUI
      * Backend
        * Python
        * FastAPI
    * 環境設定
      * HomeBrew(WSL+Ubuntu 22.0.4)
      * Node.js 16 >
      * NVM（Node.jsバージョン管理ソフト)
      * Python 3.8 >
      * Pip3
      * VSCode
        * Remote Development(SSH)
        * CodeSpellChecker
        * ESLint(JavaScript)
        * Black/CornFlake(Python)
        * Prettier(Code Formatter)
      * GitHub Copilot
        * 学生アカウントなら無料
          * https://qiita.com/SNQ-2001/items/796dc5e794ac3f57a945
      * Dockerは使わない
  * 12/19
    * SSH設定
      * 各自のPublicKeyをシェア
      * ~/.ssh/configを編集
        * `Host aki
           HostName JohnDoe's IP address
           User johndoe
           IdentitiesOnly yes
           Port 50022
           IdentityFile ~/.ssh/your.pem`
      * 接続確認
        * `ssh aki`
  * 12/22
    * Sprint Review