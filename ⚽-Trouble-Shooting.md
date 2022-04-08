## 이탈처리 및 인원 동기화
 > 방에 입장한 사람 수를 셀 때, socket 서버에서의 수, client에서의 수, DB에서의 수가 동기화되어야 한다.

 client에서 방 입장과 방 퇴장 API를 요청할 때마다 DB에서 인원수를 업데이트를 해주는 방식으로 진행을 했다. 이 경우 동기화가 깨질 수 있는 상황들이 존재했다.

1. 방 카드를 클릭하는 것이 아닌, 링크를 입력해서 방에 입장하는 상황
2. 나가기 버튼이 아닌, 뒤로 가기나 창 닫기로 방을 나가는 상황

> client에서의 API 요청이 아니라, socket서버에서 발생하는 disconnecting 이벤트에 따라 DB에 접근하여 인원 수를 업데이트해주는 방식으로 변경.
>
> 이를 통해 socket에 연결되고 연결해제되는 다양한 상황들에서 인원수를 동기화할 수 있었다.
 
<br>

## 유튜브 및 타이머 시간동기화
 > 영상 시작 전 카운트다운 타이머와 영상시작 후 현재 동영상 플레이 시간 타이머가 동기화되어야 한다.
 1. 영상 시작 전 타이머의 경우, 유튜브 영상을 재생할 때 타이머를 사용자가 미리 설정해둔 몇 분후라는 시간을 기준으로 그 값에서 setInterval로 1씩 빼가면서 그 값이 0이 되면 동영상을 재생시켰다. 그러다보면 사용자의 컴퓨터가 중간에 문제가 있어서 밀리게 되면, 그만큼 동영상 재생 시점이 차이가 났다.
 2. 현재 동영상 플레이시간 타이머의 경우, 예정시각- 현재시각의 절댓값으로 값을 처리했다. 이 경우 중간에 동영상이 버퍼링이 되면 점점 차이가 날 수 있는 상황이 발생했고, 크롬에서 비활성화된 창의 setInterval을 후순위로 처리하는 것 같았다.

> 1번의 경우:  setInterval에서의 기준을 시간이 아닌 시각으로 잡았다. getTime메써드를 이용해 현재 시각을 받아오고, 지정해둔 동영상 예정시각- 현재시각의 차이를 계속 계산해주면서 타이머로 표시했고, 그 차이가 0보다 작으면 동영상을 재생시키는 방식으로 시작하는 시점을 동기화시킬 수 있었고, 이 경우에는 사용자가 중간에 들어오는 경우도 계산될 수 있었다.
>
> 2번의 경우 : react-player에서 제공하는 동영상의 현재 시점을 setInterval로 받아와서 redux를 이용해 해당 컴포넌트로 넘겨줘서 해결. 또 서버와의 소켓을 이용한 방법도 고려했는데, 서버 역시 같은 방식으로 처리를 해서 넘겨줄 뿐이라고 판단하여, 서버와의 통신을 줄이는 편이 낫다고 판단하여 프론트측에서 처리했다.

<br>

## 재렌더링 이슈

 > setInterval로 영상의 현재 시각을 받아오는 코드를 추가 하는 과정에서, 컴포넌트가 리렌더링이 되면서 부담이 가는 것들 확인. 리렌더링을 줄여보고자 함.

상황(디테일 페이지라는 부모 컴포넌트 아래에 유튜브영상 컴포넌트, 프로그래스바 컴포넌트, 영상통화 컴포넌트 등이 존재하는 구조)
1. 유튜브 영상 컴포넌트에서 시작 전 타이머를 구현했고 그 값을 해당 컴포넌트에서 state로 관리하고 있음. state값이 변하게 되니 해당 컴포넌트 전체가 setInterval이 실행될 때마다 리렌더링되는 상황.
2. 유튜브 플레이어의 현재 시간을 setInterval로 받아와서, 프로그래스바 컴포넌트에 지속적으로 값을 표시를 하려고 하는데, (형제관계인) 비디오 컴포넌트의 시간을 프로그래스 컴포넌트로 전달해줌에 있어, 부모 컴포넌트의 state를 거치니 세 컴포넌트가 모두 리렌더링 되고 있는 상황

결국 state값이 변하면서 해당 컴포넌트가 리렌더링 되는 당시 코드로써는 지극히 자연스러운 현상.

> 우선 해당 state와 관련 없는 컴포넌트들이 리렌더링이 되는 것은 React.memo를 사용하여 최소화.
>
> 1번의 경우: 로직을 분리시키는 방향으로, 해당 파일 내에서 컴포넌트를 한 단계 더 분리시킴. 
타이머와 영상을 한 번 더 분리하여, 리렌더링 되는 컴포넌트의 볼륨을 줄이는 방향으로  진행하여 해결.
>
> 2번의 경우: 상태관리 라이브러리인 리덕스를 사용해서, 디테일 페이지를 거치지않고, dispatch와 useSelector을 이용해 값을 받아옴으로써 렌더링을 막음. 또 컴포넌트가 재렌더링되는 과정에서 socket부분이 재연결되면서 문제가 발생됨을 확인. useEffect에 소켓관련 함수를 넣고 dependency를 설정해줌으로써 소켓이 렌더링시마다 재연결되는 문제를 해결.

<br>

## 기기에 따른 화면(반응형)
1. 메인 영상(유튜브)과 유저 영상(화상)의 충분한 자리 확보를 위하여 홈트게더의 주 디바이스는 태블릿 가로와 PC로 정했다. 모바일로 접속 시에는 랜딩페이지를 띄워 기기를 전환할 수 있도록 유도했고, 태블릿 세로일 땐 화면 자체를 90도로 회전한 화면을 띄워 유저들이 자연스럽게 가로 모드 전용임을 인식할 수 있게끔했다.
2. 화면을 회전시켰을 때 기존에 설정해두었던 px들을 전부 다르게 변경해야하는 일들이 발생했다. 그리고 회전시켰을 때 overflowX를 hidden으로 설정하면 해결되는 문제였지만, 90도로 회전시키면서 overflowX가 필요한 상황이어 두 가지가 부딪혔다.
3. 화면을 전환했을 때 반응형 웹페이지를 염두에 두는 경우에는 px로 지정하는 것보다는 vw, vh로 작업하는 것이 좋을 것 같다고 생각했다.
4. 웹 배포를 얼마 남지 않은 시점이었고, 가로 화면으로 전환했을 때 실제 가로모드의 레이아웃과 차이가 있어 화면이 바뀌는 것이 웹 페이지의 퀄리티를 떨어트린다는 생각이 들어 해당 방법을 포기하고, 태블릿의 세로모드일 경우에도 랜딩 페이지를 띄우는 것으로 마무리했다.

<img align="center" width="670" alt="스크린샷 2022-04-02 오후 8 15 45" src="https://user-images.githubusercontent.com/97436315/161387369-8bf1be70-0864-418e-a65c-f7477b427552.png">

### 미디어쿼리 : @media 와 matchMedia메소드
1. 이 때, MatchMedia 메소드를 이용하여 미디어쿼리 조건에 도달할 경우 해당 랜딩페이지를 띄울 수 있도록 했지만, 재렌더링이 일어나야만 해당 랜딩페이지가 나타나는 문제와 마주했다.
2. 모바일 랜딩 페이지는 MatchMedia 메소드를 이용해 모바일로 ‘접속'시 모바일인지 아닌지를 판단해 띄우기로 하고, 태블릿 세로형 랜딩페이지는 MatchMedia가 아니라 CSS에 미디어쿼리를 작성하여, 해당 조건에 도달할 경우 랜딩 페이지를 띄우는 방법으로 했다.
<img align="center" width="744" alt="스크린샷 2022-04-02 오후 8 22 12" src="https://user-images.githubusercontent.com/97436315/161387349-41bfd9f6-2735-43a3-994e-6c70688aa775.png">

3. 홈페이지에서 태블릿 세로 모드만큼 가로를 줄이면 즉각적으로 태블릿 세로형 랜딩페이지가 나타남을 확인할 수 있어, PC에서도 일정 크기 이상을 유지하여 웹 페이지를 우리의 의도대로 이용할 수 있게끔 유도할 수 있었다. 



<br>

## 이모티콘 사용시 User Socket id 유실이슈

**1. 문제점**

> 격려하기 기능 사용 시 사용한 사람의 화면에서는 이모티콘이 보이지만, 상대방의 화면에서는 보이지 않는 현상.

![이모티콘 사용시](https://user-images.githubusercontent.com/98517680/161411969-5931fc8c-8217-4ac7-9696-a53bbb0c2a65.png)

<이모티콘 사용예시>

**2. 문제 파악**

**2-1. 1차 파악**

초기에 생각했을 때, 자신의 화면에 나타나는 부분은 jquery의 영역이기 때문에, 문제는 socket에서 발생한다고 생각했다.

아래 코드는 프로젝트 socket을 통해 이모티콘을 주고 받는 부분이다.

```javascript
//자신의 화면에 이모티콘을 띄우는 부분
function showEmoji() {
  const myArea = document.querySelector("#mystream");
  const emojiBox = document.createElement("h1");
  emojiBox.innerText = "👍";
  myArea.appendChild(emojiBox);
  setTimeout(() => {
    emojiBox.hidden = true;
  }, 2000);
  socket.emit("emoji"); //socket 통신 부분.
}
```

위 코드에서 확인 할 수 있듯이, 이모티콘을 사용하는 사람이 socket을 통해 server에 "emoji"라는 이벤트를 보내면,

```javascript
socket.on("emoji", () => {
  socket.to(myRoomName).emit("emoji", socket.id);
});
```

server는 이벤트를 감지하여 방을 만들 때 생성 되었던 user의 socket id를 보내주게 되고

```javascript
// 여긴 다른 사람들에게 띄우는 부분
socket.on("emoji", (remoteSocketId) => {
  const remoteDiv = document.querySelector(`#${remoteSocketId}`);
  const emojiBox = document.createElement("button");
  emojiBox.innerText = "👍";
  remoteDiv.appendChild(emojiBox);
  setTimeout(() => {
    emojiBox.hidden = true;
  }, 2000);
});
```

방안에 있는 사람들은 remoteSocketId라는 이름으로 socketid를 받게 된다.<br> 그 후 동일한 socket id를 가진 div를 찾게 되는데, 이는 본인을 제외한 다른 사용자의 stream을 div에 넣을 때 해당 div의 아이디를 socket id로 하였기 때문이다. <br>코드는 아래와 같다.

```javascript
async function paintPeerFace(peerStream, id, remoteNickname) {
  try {
    const videoGrid = document.querySelector("#video-grid");
    const video = document.createElement("video");
    const peername = document.createElement("h3");
    const div = document.createElement("div");
    div.id = id; //다른 사용자들의 div아이디 = socket id
    video.autoplay = true;
    video.playsInline = true;
    video.srcObject = peerStream;

    peername.innerText = `${remoteNickname}`;
    peername.style.color = "white";

    div.appendChild(peername);
    div.appendChild(video);
    video.className = "memberVideo";
    peername.className = "nickNameBox";
    videoGrid.appendChild(div);
  } catch (error) {
    console.log(error);
  }
}
```

문제는 여기서 발 생하는 듯했다.

**즉, server에서 보내주는 socket id와 동일한 socket id를 가지고 있는 div를 찾지 못한다는 것이다.**

이러한 현상의 발생원인을 알기 위해서는, 제일 먼저 server에서 저장하는 socket id를 확인해 볼 필요가 있었다.<br> 왜냐하면 프론트 쪽에서는 보내주는 것 없이 받아서 사용하는데, 찾지 못한다는 건 뭔가 다른 socket id를 전송해주고 있다는 것을 의미하기 때문이다.

**2-2. 2차 파악**

**도대체 어떤 socket id를 받아 오길래, 맞는 div를 찾지 못하는걸까?**

아래 코드는 처음 방에 입장하게 되면 일어나는 내용이다.<br> (아래 코드가 실행 되기 전 방의 여부를 체크하는 logic이 있다.)

```javascript
socket.on("join_room", (roomName, nickname) => {
  //방 상태를 체크하는 로직이 진행 된 후, 방으로 입장하는 단계

  console.log("처음 방에 입장했을 때 생성되는 socket id", socket.id);
  socket.join(roomName);
  socket.emit("accept_join", targetRoomObj.users, socket.id);
});
```

아래 코드는 이모티콘을 눌렀을 때 socket id에 발생하는 변화를 확인하기 위한 내용이다.

```javascript
socket.on("emoji", () => {
  console.log("이모티콘을 눌렀을 때 새롭게 생성되는 socket id", socket.id);
  socket.to(myRoomName).emit("emoji", socket.id);
});
```

server단에서 확인한 두 개의 console.log에 담긴 내용를 비교해 보면,

![클릭할때마다 달라지는 socket id](https://user-images.githubusercontent.com/98517680/161412054-37648871-89f5-4ab2-8284-881055223bb1.png)

처음 2명의 유저의 입장으로 생성된 socket id와 이모티콘 event가 발생했을 때 생성되는 socket id가 다른 것을 찾을 수 있었다.

이러한 이유로 프론트에서 socket id를 받아도 맞는 div를 찾지 못했기 떄문에 해당 사용자에 이모티콘을 띄워줄수 없었던 것이다.

**2-3. 3차 파악**

**그렇다면 이렇게 다른 socket id가 생기는 이유는 뭘까**

> **socket 내부에서 생성되는 여러개의 sids때문일까?**

가장 먼저 socket이라는게 어떻게 생겨먹은 건지 궁금해서 console.log를 통해 확인하다 우연히 발견한 내용이라서, 이것이 확실한 원인이라고 할 수 있을지는 모르겠다.

socket을 콘솔에 찍어보면 굉장히 많은 내용이 나오게 되는데, 그중에서도 sids라는게 있었다.

![socket 콘솔로그](https://user-images.githubusercontent.com/98517680/161412124-3fdececa-2b79-4508-9704-02ac8acca9fa.png)

확인을 해보니 처음 입장하게 되었을 때 생성되는 socket id가 그안에 있었다.

![sids 안에 있는 socket id](https://user-images.githubusercontent.com/98517680/161412015-745a9faa-da06-487b-abbf-ad9c49372364.png)

그레서 이를 보고는 socket안에서 생성되는 여러개의 socket id중에 하나를 랜덤으로 배정하는 방식인가 했다.

그렇다고 하기엔 이모티콘 기능을 실행 했을 때 생성되는 socket id는 sids안에서 찾을 수 없었다.

그래서 이것이 원인은 아닌 듯 했다.

그래서 일단은 socket id의 불변성을 유지하기 위해한 방법을 찾아봐야 했다.

**3. 해결방안**

> **어떻게 socket id의 불변성을 유지할 수 있을까.**

사실 왜 socket id가 계속해서 변하는지에 대한 근본적인 원인을 찾지 못한 상태이지만, 일단 MVP 완성을 위해서 선택한 방법은 "useState"이다.

useState는 리액트 16.8 에서 도입된 기능 중 하나로 함수형 컴포넌트에서도 상태를 관리할 수 있게 하는 Hook이다.

먼저 사용자가 socket을 통해 입장하게 되면 server쪽에서 socket id를 보내주게 되는데,

```javascript
socket.join(roomName);
//socket id를 보내주는 부분
socket.emit("accept_join", targetRoomObj.users, socket.id);
socket.emit("checkCurStatus", mediaStatus[roomName]);
```

프론트에서는 그 아이디를 받아 useState로 관리하는 것이다.

```javascript
const [socketID, setSocketID] = useState("");
//
//
//
socket.on("accept_join", async (userObjArr, socketIdformserver) => {
  const length = userObjArr.length;
  //카메라, 마이크 가져오기
  await getMedia();
  setSocketID(socketIdformserver);
  changeNumberOfUsers(`${peopleInRoom} / 5`);
});
```

이렇게 저장된 socket id는 "emoji" event를 socket을 통해 server로 보낼 때 방이름과 같이 보냄으로서 불변성을 유지 할 수 있었다.

```javascript
// 내 화면에 띄우는 부분
   showEmoji: () => {
      const myArea = document.querySelector("#mystream");
      const emojiBox = document.createElement("img");
      emojiBox.src = HiFive;
      myArea.appendChild(emojiBox);
      setTimeout(() => {
        myArea.removeChild(emojiBox);
      }, 2000);
      emojiBox.className = "emojiBox";
      socket.emit("emoji", roomName, socketID);
    },
  }));
```

```javascript
// 여긴 다른 사람들에게 띄우는 부분
socket.on("emoji", (remoteSocketId) => {
  const remoteDiv = document.getElementById(`${remoteSocketId}`);
  const emojiBox = document.createElement("img");
  emojiBox.src = HiFive;

  emojiBox.className = "emojiBox";
  if (remoteDiv) {
    remoteDiv.appendChild(emojiBox);
    setTimeout(() => {
      remoteDiv.removeChild(emojiBox);
    }, 2000);
  }
});
```

**+ 추가 사항**

_useEffect로 묶이지 않은 socket Event 때문이라고?😨_

사실 이 부분은 멘토링 과정에서 코드 리뷰를 하다가 나온 내용이다. 멘토님이 코드를 보시고는 useEffect에 넣지 않으면 state가 바뀔 때 마다 페이지가 리-렌더링 될 것이고, 그러면 그때 마다 새로운 socket이 연결되는 것이라고 하셨다.

**즉, useEffect안에 socket Event들이 있지 않을 경우**

> state 변동 ➡ page 리렌더링 ➡ socket 재연결 ➡ socket id 재생성

그도 그럴 것이, 버튼들의 state를 제일 부모 컴포넌트에서 관리하고 있엇고, 영상통화을 관리하는 컴포넌트는 자식 컴포넌트 였기 때문에, 재렌더링으로 인해 socket이 계속해서 재연결되고 있었던 것이다.

그래서 이후 useState로 관리를 해주고 useEffect 안에 모든 socket함수를 넣고 나니, 렌더링 되는 과정도 브라우저에서 경량화 된 것을 체감할 수 있었다.

4. 결론

**Socket Event를 관리 할 때는 useEffect안에 넣어둠으로써 재렌더링을 방지하고, 데이터가 유실 될 경우 useState를 통해 관리할 수 있다.**

