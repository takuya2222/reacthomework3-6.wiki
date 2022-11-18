Welcome to the reacthomework3-6 wiki!

◎モーダルから投げ銭機能
・送るの画面から自分の残高のみを記載させる
・モーダル内の残高と、上の残高も反映させる必要あり
・TransferModal.jsにbalanceをおき、setBalanceすることで
残高を表記させたいが、どうやってやる？
これの参考になるのが、太郎さんが設定した
const [otherUser, setOtherUser] = useState(null);
だと思う。もう一度見直すこと。

◎今必要な修正
・送るに500だけを表示させたい。今はtest2を押したら1000が
Test3を押したら2000が表示されてしまう。
→firestoreの部分から理解が必要か？

◎今まで間違えたこと。同じ過ちはしない。
Test1のwalletを見るを押した後に、
どの送るを教えても1000が表示されたのは
あなたの残高:{otherUser.balance}と設定していたため。

◎React3-6理解整理
const [otherUsers, setOtherUsers] = useState([]);を設定し、firestoreにおいてsetOtherUsers(QuerySnapshot.docs.map((doc) => doc.data()));で全てのデータを管理
→otherUsers.mapとすることで、情報を一つずつ取り出す
→const [otherUser, setOtherUser] = useState(null);を設定することで
その中の情報をさらに取り出せる。

const [otherUser, setOtherUser] = useState(null);をDashboardで設定
→otherUserをTransferModalとWalletModalにおく
→「Walletを見る」ボタンにsetOtherUser(user);をつけると
情報が更新される。（Reactの特性）
→WalletModalではotherUser.username、otherUser.balance
と記述するので、それぞれの情報が表示される。

otherUserはDashboardで設定するが、TransferModalで使う。
setOtherUserを使うのはDashboard。setOtherUserをpropsで渡す必要はない？


このsetBalanceはpropsでTransferModal.jsに渡さなくても、自動的に
TransferModal.jsのbalanceも更新される
こちらもその認識で問題ございません。
setBalanceはDashbojrd.jsの中で使用して、変更された値であるbalanceのみをTransferModalに渡します。

◎投げ銭機能に必要な要素