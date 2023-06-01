# 振り返り
- 分割代入=>定義した名前を簡潔に記入できる手法=>"const { name, age } = myProfile;"を書くことによって簡素化できる
例）const myProfile = {
name: "あいすけ",
age: 28,
};
const message1 = `名前は${myProfile.name}です。年齢は${myProfile.age}歳です。`;
console.log(message1);

const { name, age } = myProfile;
const message1 = `名前は${name}です。年齢は${age}歳です。`;
console.log(message1);