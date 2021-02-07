# 概要
靴を履かせた際に靴底の部分が地面以下にめり込んでしまう問題の対処方法として
yaguraさんの記事[[VRChat] 靴底の分だけ足を浮かせる方法](https://yagura.fanbox.cc/posts/1805495)があるが、
VRM Convertor for VRChatを使いVRMから変換してきている場合、FBXを経由しないので記事の1つめのRigの方法が使えない。
2つ目の空のGameObjectを使う方法は追記されている通り致命的な問題があり使えない。
Blenderまで持っていく方法は使えるだろうが、それをやらずに済む方法を探している。
最後のSpaceDrag（や類似アプリ）を使った方法ではトラッキング位置が高くなっても結局は爪先立ちになり爪先が床にめり込む。

仁和加(niwaka)さんの[VRCで足が埋まらないようにしたい](https://niwaka.fanbox.cc/posts/1463678)はBlenderを経由する方法と、
2つ目のVRM Converter for VRChatを使う方法があり、後者はまさにVRMから持ってくる際の正攻法。
ただ、既に変換済みの場合には、そのまま適用できない。

# 後から変換する手順
nikawa法を元に後から再変換して足の高さの補正だけ取り込む手順を手探りで構築中。
おそらく以下の方法で問題ないはず。

1. 現状のプロジェクトのバックアップを取る。GitHub for Unityなどで管理していれば楽。
2. VRMを放り込んだ時にできるprefabを選び、Duplicate and Convert for VRChatの手順をniwaka法を適用して上書き再実行
3. "元の名前"(VRChat).prefab というファイルが更新されるので、これだけ受け入れる
4. 他にも"元の名前"(VRChat).Materials、"元の名前"(VRChat).VRChat以下のファイルが変更されるので、これらの変更はバックアップから取り消す
5. シーンに新たに配置されたアバターは削除し、無効化された元の配置済みアバターを有効化
6. 元のアバターに対してAnimator>Avatarの設定が消えている（Missing）ので、新しく変換されたprefab内にあるVrmAvatarを選択する

以上でVRChat上では足の高さがniwaka法の通りに補正されるが、視点の高さがずれているはずなので以下の作業も追加で行う。

1. RootのTransformでPosition Yを補正した高さ分だけ上げる
2. VRC Avatar DescriptorのView Positionを同じだけ上げる

これでUnityで編集する上で整合性のとれた状態になっているはず。