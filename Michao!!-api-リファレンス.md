- [サポート広告イベント](#support-events)
- [サポート広告メソッド](#support-methods)

## サポート広告イベント <a name="support-events"></a>

イベント | 用途 | 説明
-- | -- | --
AdLoaded | api.on('AdLoaded', function(){}); | 広告が表示の準備ができたとき、広告はAdLoadedイベントを送信します。
AdStarted | api.on('AdStarted', function(){}); | AdStartedイベントは、広告ユニットが広告を表示していることをビデオプレーヤーに通知するために送信されます。
AdVideoStart | api.on('AdVideoStart', function(){}); |　AdStartedイベントは、動画広告が再生開始していることをビデオプレーヤーに通知するために送信されます。
AdVideoFirstQuartile | api.on('AdVideoFirstQuartile', function(){}); |  AdVideoFirstQuartileイベントは、動画広告の進捗が25%時点だとビデオプレーヤーに通知するために送信されます。
AdVideoMidpoint | api.on('AdVideoMidpoint', function(){}); |  AdVideoMidpointイベントは、動画広告の進捗が50%時点だとビデオプレーヤーに通知するために送信されます。
AdVideoThirdQuartile | api.on('AdVideoThirdQuartile', function(){}); |  AdVideoFirstQuartileイベントは、動画広告の進捗が75%時点だとビデオプレーヤーに通知するために送信されます。
AdVideoComplete | api.on('AdVideoComplete', function(){}); |  AdVideoFirstQuartileイベントは、動画広告の再生が終了したとビデオプレーヤーに通知するために送信されます。
AdStopped | api.on('AdStopped', function(){}); | AdStoppedイベントは、広告が表示を停止し、すべての広告リソースがクリーンアップされたことをビデオプレーヤーに通知するために送信されます。このイベントは、ビデオプレーヤーからのstopAd()メソッドの呼び出しに対応するためのものです。
AdSkipped | api.on('AdSkipped', function(){}); | AdSkippedイベントは、広告がスキップされ、表示が停止し、すべての広告リソースがクリーンアップされたことをビデオプレーヤーに通知するために送信されます。
AdPaused | api.on('AdPaused', function(){}); | AdPausedイベントは、pauseAd()メソッドの呼び出しに対応して、広告が一時停止または停止したことを確認するために送信されます。AdPausedの送信は、広告がすべてのオーディオと進行中のアニメーションを停止したことを示します。
AdPlaying | api.on('AdPlaying', function(){}); | AdPausedおよびAdPlayingイベントは、pauseAd()およびresumeAd()メソッドの呼び出しに対応して、広告が一時停止または再生されていることを確認するために送信されます。AdPlayingの送信は、広告ユニットが一時停止したポイントから再生を再開したことを示します。
AdError | api.on('AdError', function(message, error){}); | AdErrorイベントは、広告ユニットが致命的なエラーを経験したときに送信されます。AdErrorを送信する前に、広告ユニットはすべてのリソースをクリーンアップし、保留中の広告再生をキャンセルする必要があります。
AdVolumeChange | api.on('AdVolumeChange', function(){}); | AdVolumeChangeイベントは、ビデオプレーヤーに変更を通知するために送信されます。
AdSkippableStateChange | api.on('AdSkippableStateChange', function(){}); | AdSkippableStateChangeイベントは、広告ユニットがスキップ可能になったとき、つまり広告をスキップできるようになったときに送信されます。
AdClickThru | api.on('AdClickThru', function(){}); | AdClickThruイベントは、広告クリックスルー、つまり広告のクリックが発生したときに送信されます。
AdUserClose | api.on('AdUserClose', function(){}); | AdUserCloseイベントは、ユーザーが広告上の「閉じる」ボタンをクリックしたときに送信されます。

## サポート広告メソッド <a name="support-methods"></a>

メソッド | 使用方法 | 説明
-- | -- | --
pauseAd() | api.pauseAd() | ビデオプレーヤーはpauseAd()を呼び出して広告ユニットに広告の表示を一時停止するよう促します。広告ユニットはオーディオ、アニメーション、ビデオを一時停止し、AdPausedイベントを送信します。
resumeAd() | api.resumeAd() | pauseAd()の呼び出し後、ビデオプレーヤーはresumeAd()を呼び出して広告再生を再開します。広告ユニットは再生を再開し、確認のためにAdPlayingイベントを送信します。
stopAd() | api.stopAd() | ビデオプレーヤーは広告を表示しなくなる場合や広告ユニットをキャンセルする必要がある場合にstopAd()を呼び出します。広告ユニットは広告を閉じ、リソースをクリーンアップし、AdStoppedイベントを送信します。
skipAd() | api.skipAd() | ビデオプレーヤーが実装したスキップコントロールを設定します。ビデオプレーヤーがユーザーによってアクティブ化された場合、ビデオプレーヤーはskipAd()を呼び出します。呼び出されると、広告ユニットは広告を閉じ、リソースをクリーンアップし、AdSkippedイベントを送信します。
setAdVolume(value) | api.setAdVolume(value) | 音量オプションを設定します。サポートされる値は0から1までで、例えば1は100％の音量、0.5は50％の音量を表します。
getAdVolume() | api.getAdVolume() | 現在の広告再生音量に関する詳細情報を返します。
resizeAd(int width, int height) | api.resizeAd(int width, int height) | プレーヤーのリサイズオプションを提供します。
getAdWidth() | api.getAdWidth() | 現在再生中の広告（プレーヤー）の幅を返します。
getAdHeight() | api.getAdHeight() | 現在再生中の広告（プレーヤー）の高さを返します。
getAdRemainingTime() | api.getAdRemainingTime() | ビデオプレーヤーは、広告再生中にプレーヤーのUIを更新するためにadRemainingTimeプロパティを使用することがあります。これは再生カウンターや他の広告の再生時間インジケーターを表示するために使用されます。adRemainingTimeプロパティは秒単位で提供され、adDurationプロパティで提供される総時間値に対する相対的な値です。
getAdDuration() | api.getAdDuration() | 広告の総再生時間（秒単位）を返します。
getAdSkippableState() | api().getAdSkippableState() | ビデオプレーヤーは現在の広告ユニットの[スキップ可能性]ステータス、つまり広告をスキップできるかどうかを確認するためにgetAdSkippableState()を呼び出します。呼び出されると、広告ユニットはAdSkippableStateChangeイベントが送信されたかどうかに応じて、"true"または"false"の値を返します。
remove() | api.remove() | 呼び出されると、プレーヤーインスタンスを削除します。