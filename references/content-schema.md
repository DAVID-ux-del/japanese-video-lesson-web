# 内容数据结构

沿用模板中的 `W`、`S`、`words` 和 `sentences` 数据结构。

## 单词

```js
W(surface, hiraganaReading, romaji, chineseMeaning, optionalNote)
```

每个可复用的单词或表达使用一个独立词典键。片假名的读音字段必须转换为平假名。

纯汉字词由模板为整个词添加平假名读音。纯片假名词由模板拆成逐字对应的独立 `ruby`。汉字、片假名与平假名或数字混写时，必须给词条补充 `rubyParts`，明确哪些片段需要标注：

```js
word.rubyParts = [
  { text: "この" },
  { text: "方", reading: "かた" }
];
```

只有带 `reading` 的汉字或片假名片段进入 `ruby`。原有平假名、数字和其他字符保持普通文本，不得标注振假名。

片假名片段的表面字符数必须与平假名读音字符数一致，模板会按字符顺序一一配对。例：

```text
カ → か
メ → め
ラ → ら
```

如果字符数不一致，不得退回整词合并标注；应在 `rubyParts` 中进一步拆分到可准确对应的片段。

## 句子

```js
S(id, section, surface, fullKanaReading, romaji, chineseMeaning, parts, {
  speaker: "optional",
  time: 0
})
```

模板按以下规则生成整句音频路径：

```text
./assets/audio/sentences/<id>.mp3
```

## 分词结构

使用 `p(wordKey, optionalSuffix)` 表示可点击的单词或表达。标点符号放在后缀或普通文本中。

画面中所有需要释义的汉字或片假名词都应建立对应词条，确保振假名渲染和详情面板共用同一份读音。

## 音频清单

制作过程中临时建立音频切分清单：

```text
sentence_id start_seconds end_seconds expected_text
```

从单声道工作 WAV 中使用 `ffmpeg -nostdin` 切分音频。必须添加 `-nostdin`，避免 `ffmpeg` 读取并破坏 Shell 循环的输入清单。

除非用户明确要求，否则不要把临时音频清单放入最终交付目录。

## 数字 1–10 的点击发音

数字课程中，如果 1–10 每个数字本身已经分别保存为整句 MP3，可以在单词对象上复用对应路径：

```js
word.audio = `${sentenceAudioBase}/<sentence-id>.mp3`;
```

连读句点击该数字词时，先打开词义详情，再播放对应的独立整句原声。普通课程的单词仍不得绑定或播放音频。

## 用户指定的单词点击发音

用户明确提供并授权单词朗读音频、且要求为指定词条增加点击发音时，可以将确认过顺序的录音按单词级时间戳和静音边界切分到：

```text
assets/audio/words/<word-key>.mp3
```

只给用户指定的词条增加 `audio` 字段。点击这些词条时打开详情并立即播放对应文件；没有 `audio` 字段的普通词条继续保持静音。
