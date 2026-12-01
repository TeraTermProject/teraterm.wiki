## 1. 認証器・操作
<table>
  <tr>
    <th>認証器</th>
    <th>接続・操作</th>
    <th>No.</th>
  </tr>
  <tr>
    <td rowspan="2">YubiKey NFC</td>
    <td>USB<br>PIN入力（sk鍵でverify-required/PIV鍵でPIN ALWAYSかPIN ONCE）+触る</td>
    <td>i</td>
  </tr>
  <tr>
    <td>NFC<br>PIN入力（sk鍵でverify-required/PIV鍵でPIN ALWAYSかPIN ONCE）+NFCタッチ</td>
    <td>ii</td>
  </tr>
  <tr>
    <td>YubiKey Bio</td>
    <td>USB<br>指紋タッチ</td>
    <td>iii</td>
  </tr>
</table>

おそらく i,ii,iii はアプリ側（Pageant, SSHクライアント）から見て同じ扱い


## 2. 鍵の種類
### sk鍵

<table>
  <tr>
    <th>種類</th>
    <th></th>
    <th>署名に使う秘密鍵</th>
    <th>verify-required</th>
    <th>備考</th>
    <th>No.</th>
  </tr>
  <tr>
    <td rowspan="4">sk鍵</td>
    <td rowspan="2">Non-Resident</td>
    <td rowspan="2">id_xxxxx_sk 内に Key Handle<br>YubiKey 内の FIDO master key と Key Handle から毎回同じ秘密鍵を復元</td>
    <td>あり</td>
    <td></td>
    <td>A</td>
  </tr>
  <tr>
    <td>なし</td>
    <td>タッチだけで通るので危険？</td>
    <td>B</td>
  </tr>
  <tr>
    <td rowspan="2">Resident</td>
    <td rowspan="2">YubiKey 内に保存された秘密鍵</td>
    <td>あり</td>
    <td></td>
    <td>C</td>
  </tr>
  <tr>
    <td>なし</td>
    <td>タッチだけで通るので危険？</td>
    <td>D</td>
  </tr>
</table>

鍵の種類・署名方式が sk-ecdsa-sha2-nistp256@openssh.com または sk-ssh-ed25519@openssh.com しか選べない。

### PIV 鍵

| 種類 | 署名に使う秘密鍵 |
|-|-|
| PIV鍵 | YubiKey 内に保存された秘密鍵 |

| --pin-policy＼--touch-policy  | NEVER | ALWAYS | CACHED | 備考 |
|-|-|-|-|-|
| NEVER | イ. 刺さっているだけで通る？危険？ | ロ. タッチだけで通るので危険？ | ハ. ← | 9e の default |
| ONCE | ハ. | ニ. この辺を使う？ | ホ. | 9a の default |
| ALWAYS | ヘ. | ト. | チ. | 9c の default |

鍵の種類は sk- ではない種類となる。そのため従来の TTSSH でも使える。<br>
鍵の種類は rsa, ecdsa, ed25519 などいろいろ使える。


## 3. TTSSH の認証方式と 鍵の種類と YubiKey の呼び出し

<table>
  <tr>
    <th>認証方式</th>
    <th>鍵の種類</th>
    <th>呼び出し</th>
    <th>備考</th>
    <th>No.</th>
  </tr>
  <tr>
    <td rowspan="3">pageant</td>
    <td>sk鍵</td>
    <td rowspan="3">Pageant プロトコル<br>本家 Pageant は非対応・PuTTY-CAC の Pageant</td>
    <td>Pageant で「Add FIDO Key」から登録</td>
    <td>α</td>
  </tr>
  <tr>
    <td rowspan="2">PIV 鍵</td>
    <td>Pageant で「Add PKCS Cert」から登録</td>
    <td>β</td>
  </tr>
  <tr>
    <td>Pageant で「Add CAP Cert」から登録</td>
    <td>γ</td>
  </tr>
  <tr>
    <td rowspan="3">publickey</td>
    <td>sk鍵</td>
    <td>自力で WebAuthn API を呼ぶ</td>
    <td></td>
    <td>δ</td>
  </tr>
  <tr>
    <td rowspan="2">PIV 鍵</td>
    <td>自力で PKCS#11 を呼ぶ</td>
    <td></td>
    <td>ε</td>
  </tr>
  <tr>
    <td>自力で CAPI を呼ぶ</td>
    <td></td>
    <td>ζ</td>
  </tr>
</table>
