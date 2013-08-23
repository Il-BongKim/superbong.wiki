#Bugs Plugin App Api#

벅스 Plugin Api 는 외부앱에서 벅스 서비스를 간단하게 이용할수 있도록 안드로이드 Broadcast Message / Provider 방식으로 구현되어 안드로이드 앱에서 간단하게 적용할수 있습니다. 

음악 재생 컨트롤은 Broadcast Message 를 통해서 이루어 지고
벅스 실시간 차트 , 앨범 차트 등 Meta Data를 포함하는 데이터들은 Provider 를 이용합니다.


##Music Control##

 - 음악 오픈 (open)
 - 이전 (previous)
 - 다음 (next)
 - 뮤직 재생 (togglepause)
 - 멈춤 (pause)
 - 중지 (stop)
 - 재생중인 곡정보 요청 (info)
 - 재생중인 위치 요청 (progress)
 - 리피트 모드 설정 (repeatmode)
 - 셔플 모드 설정 (shufflemode)

###Writting code ###


    public static final String MEDIA_MESSAGE = "com.neowiz.android.bugs.pluginprovider.action.MEDIA_BUTTON"
    
    	private void sendBroadcast(String cmd) {
    		Intent intent = new Intent(MEDIA_MESSAGE);
    		intent.putExtra("command", cmd);
    		this.getApplicationContext().sendBroadcast(intent);
    	}
    
    sendBroadcast("previous");
    sendBroadcast("next");
    sendBroadcast("togglepause");
    sendBroadcast("open", "playpos", position);
    sendBroadcast("pause");
    sendBroadcast("stop");
    sendBroadcast("info");
    sendBroadcast("progress");
    sendBroadcast("repeatmode", "repeatmode", repeatmode);
    sendBroadcast("shufflemode", "shufflemode", shufflemode);
    
    




  [1]: http://posterous.com/help/markdown
  [2]: https://github.com/derobins/wmd
  [3]: http://posterous.com
  [4]: http://bugs.com
  [5]: http://placehold.it/350x150
  [6]: http://daringfireball.net/projects/markdown/