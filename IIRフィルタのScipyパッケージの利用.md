## ScipyのIIRフィルタ関連関数

- b,a = iirdesign()
 - scipy.signal.iirdesign(wp, ws, gpass, gstop, analog=False, ftype='ellip', output='ba')

 - Complete IIR digital and analog filter design.

 - Given passband and stopband frequencies and gains, construct an analog or digital IIR filter of minimum order for a given basic type. Return the output in numerator, denominator (‘ba’) or pole-zero (‘zpk’) form.

- b,a = iirfilter()

 - scipy.signal.iirfilter(N, Wn, rp=None, rs=None, btype='band', analog=False, ftype='butter', output='ba')
 
 - IIR digital and analog filter design given order and critical points.

 - Design an Nth order digital or analog filter and return the filter coefficients in (B,A) (numerator, denominator) or (Z,P,K) form.


## サンプルコード
### 参考
[Python によるオーディオ処理](http://kaiseki-web.lhd.nifs.ac.jp/wiki/index.php/Python_%E3%81%AB%E3%82%88%E3%82%8B%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%AA%E5%87%A6%E7%90%86)

### インポート
	import scipy as sp
	import scipy.signal as sig
	import wave

### 音声データの入力

	filename='white_noise2.wav'
	wf = wave.open(filename,'rb')
	n=wf.getnframes()
	s=wf.readframes(n)
	x = sp.fromstring(s,sp.int16)

### フィルタ係数の算出
	fsamp = 44100.0
	fpass = 5000.0
	fstop = 6000.0
	wp = fpass / (fsamp / 2 )
	ws = fstop / (fsamp / 2 )
	b,a = sig.iirdesign(wp, ws, 1, 30)
	fs, h = sig.freqs(b,a)
### フィルタリング
	y = sig.lfilter(b,a,x)

### (おまけ)フィルタリング後のデータを保存
	o_filename='filtered.wav'
	wf_o=wave.open(o_filename,'wb')
	wf_o.setnchannels(1)
	wf_o.setsampwidth(2)
	wf_o.setframerate(44100)
        # 重要: データ形式をint型からstr型に変更
	wf_o.writeframes(sp.int16(y).tostring())
	wf_o.close()
	wf.close()