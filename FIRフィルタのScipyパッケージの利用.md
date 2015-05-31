

## フィルタの設計
### ナイキスト周波数が1になるように正規化
    nyq = fs / 2.0  # ナイキスト周波数
    fe1 = 1000.0 / nyq      # カットオフ周波数1
    fe2 = 3000.0 / nyq      # カットオフ周波数2
    numtaps = 255           # フィルタ係数（タップ）の数（要奇数）

### フィルタ係数の算出
    b = scipy.signal.firwin(numtaps, fe1)                         # Low-pass
    b = scipy.signal.firwin(numtaps, fe2, pass_zero=False)        # High-pass
    b = scipy.signal.firwin(numtaps, [fe1, fe2], pass_zero=False) # Band-pass
    b = scipy.signal.firwin(numtaps, [fe1, fe2])                  # Band-stop

## FIRフィルタをかける
    y = scipy.signal.lfilter(b, 1, x)
