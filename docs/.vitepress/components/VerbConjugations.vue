<template>
  <div class="table-scroll">
    <div class="table-container">
      <div class="table-frame">
        <table class="poster-table">
          <thead>
            <tr>
              <th class="th-form">
                <div class="header-actions">
                  <button type="button" class="icon-btn" title="全部展开" aria-label="全部展开" @click="expandAll">+</button>
                  <button type="button" class="icon-btn" title="全部收起" aria-label="全部收起" @click="collapseAll">−</button>
                </div>
                <div class="th-main">活用形</div>
                <div class="th-sub">变形名称</div>
              </th>
              <th class="th-g1">
                <div class="th-main">動詞Ⅰ・五段動詞</div>
                <div class="th-sub">词尾在「う段」</div>
              </th>
              <th class="th-g2">
                <div class="th-main">動詞Ⅱ・一段動詞</div>
                <div class="th-sub">イ段+る ／ エ段+る</div>
              </th>
              <th class="th-g3">
                <div class="th-main">動詞Ⅲ・不规则动词</div>
                <div class="th-sub">
                  サ変：する ／ カ変：<ruby>来<rt>く</rt></ruby
                  >る
                </div>
              </th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(row, idx) in rows" :key="row.form" :class="{ alt: idx % 2 === 1, collapsed: isCollapsed(row.form) }">
              <!-- 左侧活用形（点击折叠/展开） -->
              <td class="td-form" role="button" tabindex="0" :aria-expanded="!isCollapsed(row.form)" @click="toggleRow(row.form)" @keydown.enter.prevent="toggleRow(row.form)" @keydown.space.prevent="toggleRow(row.form)">
                <div class="form-main">
                  <span class="toggle-icon">{{ isCollapsed(row.form) ? "▸" : "▾" }}</span>
                  {{ row.form }}
                </div>
                <div class="form-sub">({{ row.note }})</div>
              </td>

              <!-- 动1：五段 -->
              <td class="td-g1">
                <div v-if="row.g1.title" class="cell-title" v-html="row.g1.title"></div>
                <div class="collapse-panel" :class="{ open: !isCollapsed(row.form) }">
                  <div class="collapse-inner">
                    <div v-for="(line, i) in row.g1.lines" :key="i" class="rule-row">
                      <span class="tag-slot">
                        <span v-if="line.sp" class="tag">特</span>
                      </span>
                      <span class="rule-text" v-html="line.rule"></span>
                      <span v-if="line.ex" class="ex-list">
                        <span v-for="(item, j) in Array.isArray(line.ex) ? line.ex : [line.ex]" :key="j" class="ex-wrap">
                          <span class="ex-tag">例</span>
                          <span class="ex" v-html="item"></span>
                        </span>
                      </span>
                    </div>
                  </div>
                </div>
              </td>

              <!-- 动2：一段 -->
              <td class="td-g2">
                <div v-if="row.g2.title" class="cell-title" v-html="row.g2.title"></div>
                <div class="collapse-panel" :class="{ open: !isCollapsed(row.form) }">
                  <div class="collapse-inner">
                    <div v-for="(line, i) in row.g2.lines" :key="i" class="simple-row">
                      <span v-if="line.sp" class="tag">特</span>
                      <span v-if="line.rule" class="rule-text" v-html="line.rule"></span>
                      <span v-if="line.ex" class="ex-wrap no-gap">
                        <span class="ex-tag">例</span>
                        <span class="ex" v-html="line.ex"></span>
                      </span>
                    </div>
                  </div>
                </div>
              </td>

              <!-- 动3：不规则 -->
              <td class="td-g3">
                <div class="collapse-panel" :class="{ open: !isCollapsed(row.form) }">
                  <div class="collapse-inner">
                    <div v-for="(line, i) in row.g3.lines" :key="i" class="simple-row">
                      <span v-if="line.sp" class="tag">特</span>
                      <span v-html="line.rule"></span>
                    </div>
                  </div>
                </div>
                <div v-if="isCollapsed(row.form)" class="collapsed-hint">点击左侧展开</div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue"

type LineItem = {
  sp?: boolean
  rule?: string
  ex?: string | string[]
}

const rows: {
  form: string
  note: string
  g1: { title?: string; lines: LineItem[] }
  g2: { title?: string; lines: LineItem[] }
  g3: { lines: LineItem[] }
}[] = [
  {
    form: "ます形",
    note: "敬体 / 礼貌体",
    g1: {
      title: "词尾变 <span class='hl'>い段</span> + ます",
      lines: [
        { rule: "う ⟶ います", ex: "<ruby>買<rt>か</rt></ruby>う ⟶ <ruby>買<rt>か</rt></ruby>います" },
        { rule: "く ⟶ きます", ex: "<ruby>書<rt>か</rt></ruby>く ⟶ <ruby>書<rt>か</rt></ruby>きます" },
        { rule: "ぐ ⟶ ぎます", ex: "<ruby>泳<rt>およ</rt></ruby>ぐ ⟶ <ruby>泳<rt>およ</rt></ruby>ぎます" },
        { rule: "す ⟶ します", ex: "<ruby>話<rt>はな</rt></ruby>す ⟶ <ruby>話<rt>はな</rt></ruby>します" },
        { rule: "つ ⟶ ちます", ex: "<ruby>待<rt>ま</rt></ruby>つ ⟶ <ruby>待<rt>ま</rt></ruby>ちます" },
        { rule: "ぬ ⟶ にます", ex: "<ruby>死<rt>し</rt></ruby>ぬ ⟶ <ruby>死<rt>し</rt></ruby>にます" },
        { rule: "ぶ ⟶ びます", ex: "<ruby>遊<rt>あそ</rt></ruby>ぶ ⟶ <ruby>遊<rt>あそ</rt></ruby>びます" },
        { rule: "む ⟶ みます", ex: "<ruby>読<rt>よ</rt></ruby>む ⟶ <ruby>読<rt>よ</rt></ruby>みます" },
        { rule: "る ⟶ ります", ex: "<ruby>帰<rt>かえ</rt></ruby>る ⟶ <ruby>帰<rt>かえ</rt></ruby>ります" },
      ],
    },
    g2: {
      title: "去「る」+ <span class='hl'>ます</span>",
      lines: [{ ex: "<ruby>食<rt>た</rt></ruby>べる ⟶ <ruby>食<rt>た</rt></ruby>べます" }],
    },
    g3: {
      lines: [{ rule: "する ⟶ します" }, { rule: "<ruby>来<rt>く</rt></ruby>る ⟶ <ruby>来<rt>き</rt></ruby>ます" }],
    },
  },
  {
    form: "て形",
    note: "接续 / 中顿",
    g1: {
      title: "音便（促音便 / 撥音便 / い音便）",
      lines: [
        {
          rule: "う・つ・る ⟶ って",
          ex: ["<ruby>買<rt>か</rt></ruby>う ⟶ <ruby>買<rt>か</rt></ruby>って", "<ruby>待<rt>ま</rt></ruby>つ ⟶ <ruby>待<rt>ま</rt></ruby>って", "<ruby>帰<rt>かえ</rt></ruby>る ⟶ <ruby>帰<rt>かえ</rt></ruby>って"],
        },
        {
          rule: "ぬ・ぶ・む ⟶ んで",
          ex: ["<ruby>死<rt>し</rt></ruby>ぬ ⟶ <ruby>死<rt>し</rt></ruby>んで", "<ruby>遊<rt>あそ</rt></ruby>ぶ ⟶ <ruby>遊<rt>あそ</rt></ruby>んで", "<ruby>読<rt>よ</rt></ruby>む ⟶ <ruby>読<rt>よ</rt></ruby>んで"],
        },
        { rule: "く ⟶ いて", ex: "<ruby>書<rt>か</rt></ruby>く ⟶ <ruby>書<rt>か</rt></ruby>いて" },
        { rule: "ぐ ⟶ いで", ex: "<ruby>泳<rt>およ</rt></ruby>ぐ ⟶ <ruby>泳<rt>およ</rt></ruby>いで" },
        { rule: "す ⟶ して", ex: "<ruby>話<rt>はな</rt></ruby>す ⟶ <ruby>話<rt>はな</rt></ruby>して" },
        { sp: true, rule: "<ruby>行<rt>い</rt></ruby>く ⟶ <ruby>行<rt>い</rt></ruby>って" },
      ],
    },
    g2: {
      title: "去「る」+ <span class='hl'>て</span>",
      lines: [{ ex: "<ruby>食<rt>た</rt></ruby>べる ⟶ <ruby>食<rt>た</rt></ruby>べて" }],
    },
    g3: {
      lines: [{ rule: "する ⟶ して" }, { rule: "<ruby>来<rt>く</rt></ruby>る ⟶ <ruby>来<rt>き</rt></ruby>て" }],
    },
  },
  {
    form: "た形",
    note: "过去时 / 简体过去",
    g1: {
      title: "与「て形」音便相同",
      lines: [
        {
          rule: "う・つ・る ⟶ った",
          ex: ["<ruby>買<rt>か</rt></ruby>う ⟶ <ruby>買<rt>か</rt></ruby>った", "<ruby>待<rt>ま</rt></ruby>つ ⟶ <ruby>待<rt>ま</rt></ruby>った", "<ruby>帰<rt>かえ</rt></ruby>る ⟶ <ruby>帰<rt>かえ</rt></ruby>った"],
        },
        {
          rule: "ぬ・ぶ・む ⟶ んだ",
          ex: ["<ruby>死<rt>し</rt></ruby>ぬ ⟶ <ruby>死<rt>し</rt></ruby>んだ", "<ruby>遊<rt>あそ</rt></ruby>ぶ ⟶ <ruby>遊<rt>あそ</rt></ruby>んだ", "<ruby>読<rt>よ</rt></ruby>む ⟶ <ruby>読<rt>よ</rt></ruby>んだ"],
        },
        { rule: "く ⟶ いた", ex: "<ruby>書<rt>か</rt></ruby>く ⟶ <ruby>書<rt>か</rt></ruby>いた" },
        { rule: "ぐ ⟶ いだ", ex: "<ruby>泳<rt>およ</rt></ruby>ぐ ⟶ <ruby>泳<rt>およ</rt></ruby>いだ" },
        { rule: "す ⟶ した", ex: "<ruby>話<rt>はな</rt></ruby>す ⟶ <ruby>話<rt>はな</rt></ruby>した" },
        { sp: true, rule: "<ruby>行<rt>い</rt></ruby>く ⟶ <ruby>行<rt>い</rt></ruby>った" },
      ],
    },
    g2: {
      title: "去「る」+ <span class='hl'>た</span>",
      lines: [{ ex: "<ruby>食<rt>た</rt></ruby>べる ⟶ <ruby>食<rt>た</rt></ruby>べた" }],
    },
    g3: {
      lines: [{ rule: "する ⟶ した" }, { rule: "<ruby>来<rt>く</rt></ruby>る ⟶ <ruby>来<rt>き</rt></ruby>た" }],
    },
  },
  {
    form: "ない形",
    note: "否定 / 简体否定",
    g1: {
      title: "词尾变 <span class='hl'>あ段</span> + ない",
      lines: [
        { sp: true, rule: "う ⟶ わない", ex: "<ruby>買<rt>か</rt></ruby>う ⟶ <ruby>買<rt>か</rt></ruby>わない" },
        { rule: "く ⟶ かない", ex: "<ruby>書<rt>か</rt></ruby>く ⟶ <ruby>書<rt>か</rt></ruby>かない" },
        { rule: "ぐ ⟶ がない", ex: "<ruby>泳<rt>およ</rt></ruby>ぐ ⟶ <ruby>泳<rt>およ</rt></ruby>がない" },
        { rule: "す ⟶ さない", ex: "<ruby>話<rt>はな</rt></ruby>す ⟶ <ruby>話<rt>はな</rt></ruby>さない" },
        { rule: "つ ⟶ たない", ex: "<ruby>待<rt>ま</rt></ruby>つ ⟶ <ruby>待<rt>ま</rt></ruby>たない" },
        { rule: "ぬ ⟶ なない", ex: "<ruby>死<rt>し</rt></ruby>ぬ ⟶ <ruby>死<rt>し</rt></ruby>なない" },
        { rule: "ぶ ⟶ ばない", ex: "<ruby>遊<rt>あそ</rt></ruby>ぶ ⟶ <ruby>遊<rt>あそ</rt></ruby>ばない" },
        { rule: "む ⟶ まない", ex: "<ruby>読<rt>よ</rt></ruby>む ⟶ <ruby>読<rt>よ</rt></ruby>まない" },
        { rule: "る ⟶ らない", ex: "<ruby>帰<rt>かえ</rt></ruby>る ⟶ <ruby>帰<rt>かえ</rt></ruby>らない" },
        { sp: true, rule: "ある ⟶ ない" },
      ],
    },
    g2: {
      title: "去「る」+ <span class='hl'>ない</span>",
      lines: [{ ex: "<ruby>食<rt>た</rt></ruby>べる ⟶ <ruby>食<rt>た</rt></ruby>べない" }],
    },
    g3: {
      lines: [{ rule: "する ⟶ しない" }, { rule: "<ruby>来<rt>く</rt></ruby>る ⟶ <ruby>来<rt>こ</rt></ruby>ない" }],
    },
  },
  {
    form: "意志形",
    note: "劝诱 / 打算",
    g1: {
      title: "词尾变 <span class='hl'>お段</span> + う",
      lines: [
        { rule: "う ⟶ おう", ex: "<ruby>買<rt>か</rt></ruby>う ⟶ <ruby>買<rt>か</rt></ruby>おう" },
        { rule: "く ⟶ こう", ex: "<ruby>書<rt>か</rt></ruby>く ⟶ <ruby>書<rt>か</rt></ruby>こう" },
        { rule: "ぐ ⟶ ごう", ex: "<ruby>泳<rt>およ</rt></ruby>ぐ ⟶ <ruby>泳<rt>およ</rt></ruby>ごう" },
        { rule: "す ⟶ そう", ex: "<ruby>話<rt>はな</rt></ruby>す ⟶ <ruby>話<rt>はな</rt></ruby>そう" },
        { rule: "つ ⟶ とう", ex: "<ruby>待<rt>ま</rt></ruby>つ ⟶ <ruby>待<rt>ま</rt></ruby>とう" },
        { rule: "ぬ ⟶ のう", ex: "<ruby>死<rt>し</rt></ruby>ぬ ⟶ <ruby>死<rt>し</rt></ruby>のう" },
        { rule: "ぶ ⟶ ぼう", ex: "<ruby>遊<rt>あそ</rt></ruby>ぶ ⟶ <ruby>遊<rt>あそ</rt></ruby>ぼう" },
        { rule: "む ⟶ もう", ex: "<ruby>読<rt>よ</rt></ruby>む ⟶ <ruby>読<rt>よ</rt></ruby>もう" },
        { rule: "る ⟶ ろう", ex: "<ruby>帰<rt>かえ</rt></ruby>る ⟶ <ruby>帰<rt>かえ</rt></ruby>ろう" },
      ],
    },
    g2: {
      title: "去「る」+ <span class='hl'>よう</span>",
      lines: [{ ex: "<ruby>食<rt>た</rt></ruby>べる ⟶ <ruby>食<rt>た</rt></ruby>べよう" }],
    },
    g3: {
      lines: [{ rule: "する ⟶ しよう" }, { rule: "<ruby>来<rt>く</rt></ruby>る ⟶ <ruby>来<rt>こ</rt></ruby>よう" }],
    },
  },
  {
    form: "命令形",
    note: "强烈命令",
    g1: {
      title: "词尾变 <span class='hl'>え段</span>",
      lines: [
        { rule: "う ⟶ え", ex: "<ruby>買<rt>か</rt></ruby>う ⟶ <ruby>買<rt>か</rt></ruby>え" },
        { rule: "く ⟶ け", ex: "<ruby>書<rt>か</rt></ruby>く ⟶ <ruby>書<rt>か</rt></ruby>け" },
        { rule: "ぐ ⟶ げ", ex: "<ruby>泳<rt>およ</rt></ruby>ぐ ⟶ <ruby>泳<rt>およ</rt></ruby>げ" },
        { rule: "す ⟶ せ", ex: "<ruby>話<rt>はな</rt></ruby>す ⟶ <ruby>話<rt>はな</rt></ruby>せ" },
        { rule: "つ ⟶ て", ex: "<ruby>待<rt>ま</rt></ruby>つ ⟶ <ruby>待<rt>ま</rt></ruby>て" },
        { rule: "ぬ ⟶ ね", ex: "<ruby>死<rt>し</rt></ruby>ぬ ⟶ <ruby>死<rt>し</rt></ruby>ね" },
        { rule: "ぶ ⟶ べ", ex: "<ruby>遊<rt>あそ</rt></ruby>ぶ ⟶ <ruby>遊<rt>あそ</rt></ruby>べ" },
        { rule: "む ⟶ め", ex: "<ruby>読<rt>よ</rt></ruby>む ⟶ <ruby>読<rt>よ</rt></ruby>め" },
        { rule: "る ⟶ れ", ex: "<ruby>帰<rt>かえ</rt></ruby>る ⟶ <ruby>帰<rt>かえ</rt></ruby>れ" },
        { sp: true, rule: "くださる ⟶ ください" },
        { sp: true, rule: "なさる ⟶ なさい" },
        { sp: true, rule: "いらっしゃる ⟶ いらっしゃい" },
      ],
    },
    g2: {
      title: "去「る」+ <span class='hl'>ろ</span>",
      lines: [{ ex: "<ruby>食<rt>た</rt></ruby>べる ⟶ <ruby>食<rt>た</rt></ruby>べろ" }, { sp: true, rule: "くれる ⟶ くれ" }],
    },
    g3: {
      lines: [{ rule: "する ⟶ しろ／せよ" }, { rule: "<ruby>来<rt>く</rt></ruby>る ⟶ <ruby>来<rt>こ</rt></ruby>い" }],
    },
  },
  {
    form: "禁止形",
    note: "禁止动作",
    g1: {
      title: "基本形 + <span class='hl'>な</span>",
      lines: [{ ex: "<ruby>書<rt>か</rt></ruby>く ⟶ <ruby>書<rt>か</rt></ruby>くな" }],
    },
    g2: {
      title: "基本形 + <span class='hl'>な</span>",
      lines: [{ ex: "<ruby>食<rt>た</rt></ruby>べる ⟶ <ruby>食<rt>た</rt></ruby>べるな" }],
    },
    g3: {
      lines: [{ rule: "する ⟶ するな" }, { rule: "<ruby>来<rt>く</rt></ruby>る ⟶ <ruby>来<rt>く</rt></ruby>るな" }],
    },
  },
  {
    form: "ば形",
    note: "假定条件",
    g1: {
      title: "词尾变 <span class='hl'>え段</span> + ば",
      lines: [
        { rule: "う ⟶ えば", ex: "<ruby>買<rt>か</rt></ruby>う ⟶ <ruby>買<rt>か</rt></ruby>えば" },
        { rule: "く ⟶ けば", ex: "<ruby>書<rt>か</rt></ruby>く ⟶ <ruby>書<rt>か</rt></ruby>けば" },
        { rule: "ぐ ⟶ げば", ex: "<ruby>泳<rt>およ</rt></ruby>ぐ ⟶ <ruby>泳<rt>およ</rt></ruby>げば" },
        { rule: "す ⟶ せば", ex: "<ruby>話<rt>はな</rt></ruby>す ⟶ <ruby>話<rt>はな</rt></ruby>せば" },
        { rule: "つ ⟶ てば", ex: "<ruby>待<rt>ま</rt></ruby>つ ⟶ <ruby>待<rt>ま</rt></ruby>てば" },
        { rule: "ぬ ⟶ ねば", ex: "<ruby>死<rt>し</rt></ruby>ぬ ⟶ <ruby>死<rt>し</rt></ruby>ねば" },
        { rule: "ぶ ⟶ べば", ex: "<ruby>遊<rt>あそ</rt></ruby>ぶ ⟶ <ruby>遊<rt>あそ</rt></ruby>べば" },
        { rule: "む ⟶ めば", ex: "<ruby>読<rt>よ</rt></ruby>む ⟶ <ruby>読<rt>よ</rt></ruby>めば" },
        { rule: "る ⟶ れば", ex: "<ruby>帰<rt>かえ</rt></ruby>る ⟶ <ruby>帰<rt>かえ</rt></ruby>れば" },
      ],
    },
    g2: {
      title: "去「る」+ <span class='hl'>れば</span>",
      lines: [{ ex: "<ruby>食<rt>た</rt></ruby>べる ⟶ <ruby>食<rt>た</rt></ruby>べれば" }],
    },
    g3: {
      lines: [{ rule: "する ⟶ すれば" }, { rule: "<ruby>来<rt>く</rt></ruby>る ⟶ <ruby>来<rt>く</rt></ruby>れば" }],
    },
  },
  {
    form: "たら形",
    note: "假定 / 顺接",
    g1: {
      title: "た形 + <span class='hl'>ら</span>",
      lines: [{ ex: "<ruby>書<rt>か</rt></ruby>いた ⟶ <ruby>書<rt>か</rt></ruby>いたら" }],
    },
    g2: {
      title: "た形 + <span class='hl'>ら</span>",
      lines: [{ ex: "<ruby>食<rt>た</rt></ruby>べた ⟶ <ruby>食<rt>た</rt></ruby>べたら" }],
    },
    g3: {
      lines: [{ rule: "する ⟶ したら" }, { rule: "<ruby>来<rt>く</rt></ruby>る ⟶ <ruby>来<rt>き</rt></ruby>たら" }],
    },
  },
  {
    form: "可能形",
    note: "能够 / 可以",
    g1: {
      title: "词尾变 <span class='hl'>え段</span> + る",
      lines: [
        { rule: "う ⟶ える", ex: "<ruby>買<rt>か</rt></ruby>う ⟶ <ruby>買<rt>か</rt></ruby>える" },
        { rule: "く ⟶ ける", ex: "<ruby>書<rt>か</rt></ruby>く ⟶ <ruby>書<rt>か</rt></ruby>ける" },
        { rule: "ぐ ⟶ げる", ex: "<ruby>泳<rt>およ</rt></ruby>ぐ ⟶ <ruby>泳<rt>およ</rt></ruby>げる" },
        { rule: "す ⟶ せる", ex: "<ruby>話<rt>はな</rt></ruby>す ⟶ <ruby>話<rt>はな</rt></ruby>せる" },
        { rule: "つ ⟶ てる", ex: "<ruby>待<rt>ま</rt></ruby>つ ⟶ <ruby>待<rt>ま</rt></ruby>てる" },
        { rule: "ぬ ⟶ ねる", ex: "<ruby>死<rt>し</rt></ruby>ぬ ⟶ <ruby>死<rt>し</rt></ruby>ねる" },
        { rule: "ぶ ⟶ べる", ex: "<ruby>遊<rt>あそ</rt></ruby>ぶ ⟶ <ruby>遊<rt>あそ</rt></ruby>べる" },
        { rule: "む ⟶ める", ex: "<ruby>読<rt>よ</rt></ruby>む ⟶ <ruby>読<rt>よ</rt></ruby>める" },
        { rule: "る ⟶ れる", ex: "<ruby>帰<rt>かえ</rt></ruby>る ⟶ <ruby>帰<rt>かえ</rt></ruby>れる" },
      ],
    },
    g2: {
      title: "去「る」+ <span class='hl'>られる</span>",
      lines: [{ ex: "<ruby>食<rt>た</rt></ruby>べる ⟶ <ruby>食<rt>た</rt></ruby>べられる" }],
    },
    g3: {
      lines: [{ sp: true, rule: "する ⟶ できる" }, { rule: "<ruby>来<rt>く</rt></ruby>る ⟶ <ruby>来<rt>こ</rt></ruby>られる" }],
    },
  },
  {
    form: "受身形",
    note: "被动形",
    g1: {
      title: "词尾变 <span class='hl'>あ段</span> + れる",
      lines: [
        { sp: true, rule: "う ⟶ われる", ex: "<ruby>買<rt>か</rt></ruby>う ⟶ <ruby>買<rt>か</rt></ruby>われる" },
        { rule: "く ⟶ かれる", ex: "<ruby>書<rt>か</rt></ruby>く ⟶ <ruby>書<rt>か</rt></ruby>かれる" },
        { rule: "ぐ ⟶ がれる", ex: "<ruby>泳<rt>およ</rt></ruby>ぐ ⟶ <ruby>泳<rt>およ</rt></ruby>がれる" },
        { rule: "す ⟶ される", ex: "<ruby>話<rt>はな</rt></ruby>す ⟶ <ruby>話<rt>はな</rt></ruby>される" },
        { rule: "つ ⟶ たれる", ex: "<ruby>待<rt>ま</rt></ruby>つ ⟶ <ruby>待<rt>ま</rt></ruby>たれる" },
        { rule: "ぬ ⟶ なれる", ex: "<ruby>死<rt>し</rt></ruby>ぬ ⟶ <ruby>死<rt>し</rt></ruby>なれる" },
        { rule: "ぶ ⟶ ばれる", ex: "<ruby>遊<rt>あそ</rt></ruby>ぶ ⟶ <ruby>遊<rt>あそ</rt></ruby>ばれる" },
        { rule: "む ⟶ まれる", ex: "<ruby>読<rt>よ</rt></ruby>む ⟶ <ruby>読<rt>よ</rt></ruby>まれる" },
        { rule: "る ⟶ られる", ex: "<ruby>叱<rt>しか</rt></ruby>る ⟶ <ruby>叱<rt>しか</rt></ruby>られる" },
      ],
    },
    g2: {
      title: "去「る」+ <span class='hl'>られる</span>",
      lines: [{ ex: "<ruby>食<rt>た</rt></ruby>べる ⟶ <ruby>食<rt>た</rt></ruby>べられる" }],
    },
    g3: {
      lines: [{ rule: "する ⟶ される" }, { rule: "<ruby>来<rt>く</rt></ruby>る ⟶ <ruby>来<rt>こ</rt></ruby>られる" }],
    },
  },
  {
    form: "使役形",
    note: "让 / 使",
    g1: {
      title: "词尾变 <span class='hl'>あ段</span> + せる",
      lines: [
        { sp: true, rule: "う ⟶ わせる", ex: "<ruby>買<rt>か</rt></ruby>う ⟶ <ruby>買<rt>か</rt></ruby>わせる" },
        { rule: "く ⟶ かせる", ex: "<ruby>書<rt>か</rt></ruby>く ⟶ <ruby>書<rt>か</rt></ruby>かせる" },
        { rule: "ぐ ⟶ がせる", ex: "<ruby>泳<rt>およ</rt></ruby>ぐ ⟶ <ruby>泳<rt>およ</rt></ruby>がせる" },
        { rule: "す ⟶ させる", ex: "<ruby>話<rt>はな</rt></ruby>す ⟶ <ruby>話<rt>はな</rt></ruby>させる" },
        { rule: "つ ⟶ たせる", ex: "<ruby>待<rt>ま</rt></ruby>つ ⟶ <ruby>待<rt>ま</rt></ruby>たせる" },
        { rule: "ぬ ⟶ なせる", ex: "<ruby>死<rt>し</rt></ruby>ぬ ⟶ <ruby>死<rt>し</rt></ruby>なせる" },
        { rule: "ぶ ⟶ ばせる", ex: "<ruby>遊<rt>あそ</rt></ruby>ぶ ⟶ <ruby>遊<rt>あそ</rt></ruby>ばせる" },
        { rule: "む ⟶ ませる", ex: "<ruby>読<rt>よ</rt></ruby>む ⟶ <ruby>読<rt>よ</rt></ruby>ませる" },
        { rule: "る ⟶ らせる", ex: "<ruby>帰<rt>かえ</rt></ruby>る ⟶ <ruby>帰<rt>かえ</rt></ruby>らせる" },
      ],
    },
    g2: {
      title: "去「る」+ <span class='hl'>させる</span>",
      lines: [{ ex: "<ruby>食<rt>た</rt></ruby>べる ⟶ <ruby>食<rt>た</rt></ruby>べさせる" }],
    },
    g3: {
      lines: [{ rule: "する ⟶ させる" }, { rule: "<ruby>来<rt>く</rt></ruby>る ⟶ <ruby>来<rt>こ</rt></ruby>させる" }],
    },
  },
  {
    form: "使役受身",
    note: "被迫做 / 被使役",
    g1: {
      title: "<span class='hl'>あ段</span> + せられる ／ される",
      lines: [
        { sp: true, rule: "う ⟶ わされる", ex: "<ruby>買<rt>か</rt></ruby>う ⟶ <ruby>買<rt>か</rt></ruby>わされる" },
        { rule: "く ⟶ かされる", ex: "<ruby>書<rt>か</rt></ruby>く ⟶ <ruby>書<rt>か</rt></ruby>かされる" },
        { rule: "ぐ ⟶ がされる", ex: "<ruby>泳<rt>およ</rt></ruby>ぐ ⟶ <ruby>泳<rt>およ</rt></ruby>がされる" },
        { sp: true, rule: "す ⟶ させられる", ex: "<ruby>話<rt>はな</rt></ruby>す ⟶ <ruby>話<rt>はな</rt></ruby>させられる" },
        { rule: "つ ⟶ たされる", ex: "<ruby>待<rt>ま</rt></ruby>つ ⟶ <ruby>待<rt>ま</rt></ruby>たされる" },
        { rule: "ぬ ⟶ なされる", ex: "<ruby>死<rt>し</rt></ruby>ぬ ⟶ <ruby>死<rt>し</rt></ruby>なされる" },
        { rule: "ぶ ⟶ ばされる", ex: "<ruby>遊<rt>あそ</rt></ruby>ぶ ⟶ <ruby>遊<rt>あそ</rt></ruby>ばされる" },
        { rule: "む ⟶ まされる", ex: "<ruby>読<rt>よ</rt></ruby>む ⟶ <ruby>読<rt>よ</rt></ruby>まされる" },
        { rule: "る ⟶ らされる", ex: "<ruby>帰<rt>かえ</rt></ruby>る ⟶ <ruby>帰<rt>かえ</rt></ruby>らされる" },
      ],
    },
    g2: {
      title: "去「る」+ <span class='hl'>させられる</span>",
      lines: [{ ex: "<ruby>食<rt>た</rt></ruby>べる ⟶ <ruby>食<rt>た</rt></ruby>べさせられる" }],
    },
    g3: {
      lines: [{ rule: "する ⟶ させられる" }, { rule: "<ruby>来<rt>く</rt></ruby>る ⟶ <ruby>来<rt>こ</rt></ruby>させられる" }],
    },
  },
]

// 默认全部收起
const collapsedForms = ref<string[]>(rows.map((r) => r.form))

function isCollapsed(form: string) {
  return collapsedForms.value.includes(form)
}

function toggleRow(form: string) {
  const idx = collapsedForms.value.indexOf(form)
  if (idx === -1) {
    collapsedForms.value.push(form)
  } else {
    collapsedForms.value.splice(idx, 1)
  }
}

function expandAll() {
  collapsedForms.value = []
}

function collapseAll() {
  collapsedForms.value = rows.map((r) => r.form)
}
</script>

<style lang="scss" scoped>
$border-outer: #595757;
$border-inner: #8b8884;
$dash-light: rgba(139, 136, 132, 0.55);
$dash-dark: rgba(107, 114, 128, 0.55);

@mixin badge($bg, $mr: 3px) {
  display: inline-block;
  padding: 0 3px;
  margin-right: $mr;
  font-size: 9px;
  font-weight: 700;
  line-height: 1.25;
  color: #fff;
  background-color: $bg;
  border-radius: 2.5px;
  vertical-align: middle;
  position: relative;
  top: -0.25em;
}

.table-scroll {
  width: 100%;
  overflow-x: auto;
  margin: 16px 0;
  padding: 4px 16px 20px 4px;
  box-sizing: border-box;
}

.table-container {
  display: inline-block;
  width: fit-content;
}

.table-frame {
  display: inline-block;
  width: fit-content;
  max-width: 100%;
  border: none;
  border-radius: 8px;
  overflow: hidden;
  box-shadow:
    0 0 0 1.5px $border-outer,
    6px 8px 18px rgba(15, 23, 42, 0.22),
    2px 3px 6px rgba(15, 23, 42, 0.14);
}

.poster-table {
  width: auto;
  border-collapse: separate;
  border-spacing: 0;
  margin: 0;
  display: table;
  font-size: 13.5px;
  line-height: 1.75;
  color: #1f2937;
  font-family: "Hiragino Kaku Gothic ProN", "Yu Gothic", "Meiryo", "PingFang SC", sans-serif;

  th,
  td {
    border: none;
    border-right: 1px solid $border-inner;
    border-bottom: 1px solid $border-inner;
    padding: 9px 11px;
    vertical-align: middle;
  }

  th:last-child,
  td:last-child {
    border-right: none;
  }

  tr:last-child td {
    border-bottom: none;
  }

  thead tr:first-child th:first-child {
    border-top-left-radius: 8px;
  }
  thead tr:first-child th:last-child {
    border-top-right-radius: 8px;
  }
  tbody tr:last-child td:first-child {
    border-bottom-left-radius: 8px;
  }
  tbody tr:last-child td:last-child {
    border-bottom-right-radius: 8px;
  }

  /* 顶部四色表头 */
  .th-form {
    position: relative;
    background-color: #f3f0e4;
    color: #1f2937;
    text-align: center;
  }
  .th-g1 {
    background-color: #1e5f7c;
    color: #fff;
    text-align: center;
  }
  .th-g2 {
    background-color: #2f7d5b;
    color: #fff;
    text-align: center;
  }
  .th-g3 {
    background-color: #6b3b64;
    color: #fff;
    text-align: center;
  }

  .th-main {
    font-size: 15px;
    font-weight: 800;
  }
  .th-sub {
    font-size: 11.5px;
    font-weight: 500;
    opacity: 0.9;
    margin-top: 2px;
  }

  /* 左上角 + / − 按钮（置于文字左侧） */
  .th-form-inner {
    display: inline-flex;
    align-items: center;
    gap: 8px;
  }

  /* 左上角 + / − 按钮（绝对定位，不占用文字空间） */
  .header-actions {
    position: absolute;
    top: 5px;
    left: 5px;
    display: flex;
    flex-direction: column;
    gap: 2px;
  }

  .icon-btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 16px;
    height: 16px;
    padding: 0;
    font-size: 12px;
    font-weight: 700;
    line-height: 1;
    color: #4b5563;
    background-color: rgba(255, 255, 255, 0.7);
    border: 1px solid rgba(139, 136, 132, 0.65);
    border-radius: 3px;
    cursor: pointer;
    transition:
      background-color 0.15s,
      color 0.15s,
      border-color 0.15s;

    &:hover {
      color: #111827;
      background-color: #ffffff;
      border-color: $border-outer;
    }
  }

  /* 左侧活用形列 */
  .td-form {
    background-color: #f7f4ea;
    text-align: center;
    white-space: nowrap;
    cursor: pointer;
    user-select: none;
    transition: background-color 0.15s;

    &:hover {
      background-color: #ede8d6;
    }

    .toggle-icon {
      display: inline-block;
      width: 12px;
      font-size: 12px;
      color: #6b7280;
      margin-right: 2px;
      transition: transform 0.2s ease;
    }

    .form-main {
      font-size: 15px;
      font-weight: 800;
      color: #111827;
    }
    .form-sub {
      font-size: 11.5px;
      color: #4b5563;
      margin-top: 2px;
    }
  }

  /* 三列内容底色与显式左对齐 */
  .td-g1,
  .td-g2,
  .td-g3 {
    text-align: left;
  }

  .td-g1 {
    background-color: #f0f7fa;
    vertical-align: top;
  }
  .td-g2 {
    background-color: #eff7f3;
    vertical-align: top;
  }
  .td-g3 {
    background-color: #f7f1f6;
    vertical-align: middle;
  }

  tr.alt {
    .td-g1 {
      background-color: #e6f1f6;
    }
    .td-g2 {
      background-color: #e5f1eb;
    }
    .td-g3 {
      background-color: #f0e7ee;
    }
  }

  /* 单元格内部排版 */
  .cell-title {
    font-size: 13.5px;
    font-weight: 800;
    color: #111827;
    padding-bottom: 6px;
  }

  tr:not(.collapsed) .cell-title {
    border-bottom: 1px dashed $dash-light;
  }

  tr.collapsed .cell-title {
    padding-bottom: 0;
  }

  .collapsed-hint {
    font-size: 12px;
    color: #6b7280;
    text-align: center;
  }

  /* 平滑展开 / 收起动画 */
  .collapse-panel {
    display: grid;
    grid-template-rows: 0fr;
    opacity: 0;
    transition:
      grid-template-rows 0.35s ease,
      opacity 0.25s ease;

    &.open {
      grid-template-rows: 1fr;
      opacity: 1;
    }
  }

  .collapse-inner {
    overflow: hidden;
    min-height: 0;
  }

  .rule-row,
  .simple-row {
    font-size: 12.5px;
    color: #1f2937;
    padding: 5px 0;
    white-space: nowrap;
    text-align: left;
  }

  .rule-row {
    display: grid;
    grid-template-columns: 15px 128px 1fr;
    column-gap: 6px;
    align-items: baseline;

    & + .rule-row {
      border-top: 1px dashed $dash-light;
    }
  }

  .ex-list {
    display: flex;
    flex-direction: column;
    gap: 2px;
  }

  .simple-row {
    display: flex;
    align-items: baseline;

    & + .simple-row {
      border-top: 1px dashed $dash-light;
    }
  }

  .tag-slot {
    display: inline-block;
  }
  .rule-text {
    white-space: nowrap;
    text-align: left;
  }

  .ex-wrap {
    display: inline-flex;
    align-items: baseline;
    margin-left: 8px;
    white-space: nowrap;

    &.no-gap {
      margin-left: 0;
    }
  }

  .ex {
    color: #374151;
  }
  .tag {
    @include badge(#ea580c, 0);
  }
  .ex-tag {
    @include badge(#16a34a, 6px);
  }

  :deep(.hl) {
    color: #0369a1;
    font-weight: 800;
  }
  .td-g2 :deep(.hl) {
    color: #047857;
  }

  :deep(ruby) {
    ruby-position: over;
  }
  :deep(rt) {
    font-size: 0.65em;
    line-height: 1;
    font-weight: 500;
    color: inherit;
    opacity: 0.85;
  }
}

/* 暗黑模式集中管理 */
.dark {
  .table-frame {
    box-shadow:
      0 0 0 1.5px #6b7280,
      6px 8px 20px rgba(0, 0, 0, 0.6),
      2px 3px 6px rgba(0, 0, 0, 0.4);
  }

  .poster-table {
    color: #e5e7eb;

    th,
    td {
      border-color: #4b5563;
    }

    .th-form {
      background-color: #25282e;
      color: #f3f4f6;
    }

    .icon-btn {
      color: #d1d5db;
      background-color: rgba(255, 255, 255, 0.06);
      border-color: #4b5563;

      &:hover {
        color: #fff;
        background-color: rgba(255, 255, 255, 0.14);
        border-color: #9ca3af;
      }
    }

    .td-form {
      background-color: #25282e;
      &:hover {
        background-color: #2f333b;
      }
      .toggle-icon,
      .form-sub {
        color: #9ca3af;
      }
      .form-main {
        color: #f3f4f6;
      }
    }

    .td-g1 {
      background-color: #19262e;
    }
    .td-g2 {
      background-color: #192923;
    }
    .td-g3 {
      background-color: #291e28;
    }

    tr.alt {
      .td-g1 {
        background-color: #1e2e38;
      }
      .td-g2 {
        background-color: #1e3129;
      }
      .td-g3 {
        background-color: #322431;
      }
    }

    .cell-title {
      color: #f3f4f6;
    }
    .collapsed-hint {
      color: #9ca3af;
    }
    .rule-row,
    .simple-row {
      color: #d1d5db;
    }
    .ex {
      color: #cbd5e1;
    }

    tr:not(.collapsed) .cell-title {
      border-bottom-color: $dash-dark;
    }
    .rule-row + .rule-row,
    .simple-row + .simple-row {
      border-top-color: $dash-dark;
    }

    :deep(.hl) {
      color: #38bdf8;
    }
    .td-g2 :deep(.hl) {
      color: #34d399;
    }
  }
}
</style>
