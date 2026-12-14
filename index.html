<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>WebRTC P2P 最小テスト</title>
  <style>
    body {
      font-family: system-ui, -apple-system, sans-serif;
      background: #0f172a;
      color: #f8fafc;
      margin: 0;
      padding: 20px;
      display: flex;
      flex-direction: column;
      gap: 14px;
      max-width: 780px;
    }
    h1 { font-size: 1.2rem; margin: 0; color: #38bdf8; }
    .row { display: flex; gap: 8px; flex-wrap: wrap; }
    button {
      padding: 8px 14px;
      border-radius: 8px;
      border: none;
      font-weight: 700;
      cursor: pointer;
      background: #2563eb;
      color: #fff;
    }
    button.secondary { background: #334155; }
    button:disabled { opacity: 0.45; cursor: not-allowed; }
    textarea {
      width: 100%;
      height: 86px;
      border-radius: 8px;
      border: 1px solid #475569;
      background: #020617;
      color: #e2e8f0;
      padding: 8px;
      box-sizing: border-box;
      font-family: monospace;
      font-size: 12px;
    }
    input[type="text"] {
      flex: 1;
      min-width: 180px;
      padding: 8px 10px;
      border-radius: 8px;
      border: 1px solid #475569;
      background: #020617;
      color: #f8fafc;
    }
    #status { font-weight: 800; color: #fbbf24; }
    #log {
      background: #020617;
      border: 1px solid #334155;
      border-radius: 8px;
      padding: 10px;
      min-height: 110px;
      max-height: 200px;
      overflow-y: auto;
      font-family: monospace;
      font-size: 12px;
      white-space: pre-wrap;
    }
  </style>
</head>
<body>
  <h1>WebRTC DataChannel 最小テスト</h1>
  <div>状態: <span id="status">未接続</span></div>

  <div class="row">
    <button id="btn-host" type="button">1A. ホスト（Offer作成）</button>
    <button id="btn-answer" type="button" class="secondary">1B. ゲスト（OfferからAnswer作成）</button>
    <button id="btn-apply-answer" type="button" class="secondary">2. ホスト側：Answerを適用</button>
  </div>

  <label for="sdp-box">接続用コード（JSON）のやり取り欄</label>
  <textarea id="sdp-box" placeholder="ここに作成されたコードが出るか、相手のコードを貼り付けてな"></textarea>

  <div class="row">
    <input id="msg-input" type="text" placeholder="つながったらテストメッセージを入力..." />
    <button id="btn-send" type="button" disabled>送信</button>
  </div>

  <div id="log"></div>

  <script>
    const rtcConfig = {
      iceServers: [{ urls: 'stun:stun.l.google.com:19302' }]
    };

    let pc = null;
    let dc = null;

    const statusEl = document.getElementById('status');
    const sdpBox = document.getElementById('sdp-box');
    const msgInput = document.getElementById('msg-input');
    const btnSend = document.getElementById('btn-send');
    const logEl = document.getElementById('log');

    function addLog(text) {
      const time = new Date().toLocaleTimeString();
      logEl.textContent += `[${time}] ${text}\n`;
      logEl.scrollTop = logEl.scrollHeight;
    }

    function setStatus(text) {
      statusEl.textContent = text;
    }

    function bindDataChannel(channel) {
      dc = channel;
      dc.onopen = () => {
        setStatus('接続完了！（P2P通信OK）');
        btnSend.disabled = false;
        addLog('DataChannel がオープンしたで！');
      };
      dc.onclose = () => {
        setStatus('切断されたで');
        btnSend.disabled = true;
        addLog('DataChannel が閉じたで');
      };
      dc.onmessage = (event) => {
        addLog(`受信: ${event.data}`);
      };
    }

    function createPeerConnection() {
      if (pc) pc.close();
      pc = new RTCPeerConnection(rtcConfig);

      pc.onconnectionstatechange = () => {
        addLog(`接続状態: ${pc.connectionState}`);
      };

      pc.ondatachannel = (event) => {
        bindDataChannel(event.channel);
      };
    }

    function waitIceComplete(peerConnection) {
      return new Promise((resolve) => {
        if (peerConnection.iceGatheringState === 'complete') {
          resolve();
          return;
        }
        const check = () => {
          if (peerConnection.iceGatheringState === 'complete') {
            peerConnection.removeEventListener('icegatheringstatechange', check);
            resolve();
          }
        };
        peerConnection.addEventListener('icegatheringstatechange', check);
      });
    }

    document.getElementById('btn-host').addEventListener('click', async () => {
      createPeerConnection();
      const channel = pc.createDataChannel('battle-test');
      bindDataChannel(channel);

      setStatus('Offer作成中...');
      const offer = await pc.createOffer();
      await pc.setLocalDescription(offer);
      await waitIceComplete(pc);

      sdpBox.value = JSON.stringify(pc.localDescription);
      setStatus('Offer作成完了（ゲストにコピペしてな）');
      addLog('ホスト側 Offer を作成したで');
    });

    document.getElementById('btn-answer').addEventListener('click', async () => {
      const raw = sdpBox.value.trim();
      if (!raw) {
        addLog('先にホストの Offer をテキスト欄に貼ってな');
        return;
      }
      createPeerConnection();
      setStatus('Answer作成中...');
      const offerDesc = JSON.parse(raw);
      await pc.setRemoteDescription(offerDesc);

      const answer = await pc.createAnswer();
      await pc.setLocalDescription(answer);
      await waitIceComplete(pc);

      sdpBox.value = JSON.stringify(pc.localDescription);
      setStatus('Answer作成完了（ホストに返してな）');
      addLog('ゲスト側 Answer を作成したで');
    });

    document.getElementById('btn-apply-answer').addEventListener('click', async () => {
      const raw = sdpBox.value.trim();
      if (!pc || !raw) {
        addLog('ホスト作成済み＆ゲストの Answer を貼ってから押してな');
        return;
      }
      setStatus('Answer適用中...');
      const answerDesc = JSON.parse(raw);
      await pc.setRemoteDescription(answerDesc);
      addLog('ホスト側 Answer を適用したで');
    });

    function sendMsg() {
      const text = msgInput.value.trim();
      if (!text || !dc || dc.readyState !== 'open') return;
      dc.send(text);
      addLog(`送信: ${text}`);
      msgInput.value = '';
    }

    document.getElementById('btn-send').addEventListener('click', sendMsg);
    msgInput.addEventListener('keydown', (e) => {
      if (e.key === 'Enter') sendMsg();
    });
  </script>
</body>
</html>
