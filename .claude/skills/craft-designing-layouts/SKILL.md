---
name: craft-designing-layouts
description: "อ่านสิ่งนี้ก่อนสร้าง แก้ไข หรือตรวจสอบฟิลด์ layout ในไฟล์ .craft/file-types/<slug>.json — เช่น “ตรวจสอบ layout ของฉัน” หรือ “ปรับปรุงชีตนี้” — ครอบคลุมรูปแบบสเปก layout, คอมโพเนนต์ทั้งหมดที่ใช้ได้พร้อม props และค่า enum ที่ถูกต้อง, การผูกข้อมูลด้วย $state, เงื่อนไขการแสดงผล, repeat + editPath สำหรับตัวติดตามที่แก้ไขได้, ขั้นตอนตรวจสอบ layout และวิธี push การเปลี่ยนแปลง layout อย่างปลอดภัย"
---

# การออกแบบ Layout ของประเภทไฟล์ (workspace)

## ภาพรวม

Layout คือสเปก JSON ที่จัดเก็บไว้บนประเภทไฟล์ และใช้ควบคุมวิธีแสดงผลไฟล์ในหน้ารายละเอียดของแอป Craft ประเภทที่มี `layout` จะแสดงผลผ่านระบบคอมโพเนนต์ json-render ส่วน `"layout": null` จะกลับไปใช้การแสดงผลแบบเรียบง่าย โดยแสดงฟิลด์ทีละรายการ

สคีมาคือความหมายที่คงทนและสถานะที่เขียนแก้ไขได้ของไฟล์ ส่วน layout คือมุมมองของผู้เล่นที่มีต่อสถานะนั้น Layout เป็นหนึ่งในส่วนที่ทำให้ Craft มีรูปแบบการนำเสนอคล้ายนิยายภาพ ดังนั้นให้ออกแบบโดยคำนึงถึงสิ่งที่ผู้เล่นต้องสังเกต ตัดสินใจ และเปลี่ยนแปลง — ไม่ใช่เพียงนำทุกฟิลด์ที่จัดเก็บไว้มาวางบนหน้าจอ เก็บกฎและสถานะไว้ในสคีมา/ไฟล์ อย่าเข้ารหัสตรรกะของเกมไว้เฉพาะในการจัดวางภาพ

ใน workspace นั้น layout อยู่ในฟิลด์ `layout` ของ `.craft/file-types/<slug>.json` ขั้นตอนการแก้ไขมีดังนี้:

1. อ่านไฟล์ประเภท — `schema` จะบอกฟิลด์ทั้งหมดที่นำมา bind ได้
2. แก้ไข `layout` ในไฟล์เดียวกัน
3. เรียก `craft push --include-types` — การเปลี่ยนเฉพาะ layout จะข้ามการตรวจสอบ schema เทียบกับไฟล์ที่มีอยู่ ดังนั้นการปรับ layout จึงปลอดภัยและรวดเร็วเสมอ
4. เปิดไฟล์ประเภทนั้นในแอป Craft เพื่อดูผลลัพธ์ ส่วน `craft pull` จะดึงการแก้ไข layout ที่ทำในแอปกลับมา

**ขั้นตอนนี้ไม่มีระบบป้องกันความผิดพลาด** ต่างจากผู้ช่วยในแอป การ push จาก workspace **จะไม่** ตรวจสอบ layout เทียบกับแค็ตตาล็อกคอมโพเนนต์ ชื่อคอมโพเนนต์ที่สะกดผิด, prop ที่ไม่ถูกต้อง หรือค่า enum ที่ใช้ไม่ได้ จะถูกบันทึกไว้ตามนั้น และแสดงผลผิดหรือไม่แสดงผลเลยโดยไม่มีคำเตือน ให้คัดลอกชื่อคอมโพเนนต์, props และค่า enum จากตารางด้านล่างให้ **ตรงทุกประการ**

ฟิลด์ `layout` เป็นแหล่งข้อมูลหลัก: ไม่ว่าในไฟล์จะระบุอะไร ประเภทไฟล์ก็จะใช้ตามนั้น — ไม่มีการสร้างอะไรให้อัตโนมัติเมื่อ push (มีเพียงการแก้ไขสคีมาภายในแอปเท่านั้นที่สร้าง layout เริ่มต้นให้อัตโนมัติ) ดังนั้นเมื่อประเภทไฟล์ควรมีมากกว่าการแสดงผลเริ่มต้นแบบเรียบง่าย ให้เขียน layout เอง — นั่นคือจุดประสงค์ของเอกสารนี้ ก่อนออกแบบ ควรอ่านไฟล์ `.craft/file-types/*.json` อื่น ๆ ใน workspace คร่าว ๆ ด้วย การใช้สไตล์ layout เดิมของโปรเจกต์มักดีกว่าคิดรูปแบบใหม่ขึ้นมา

## รูปแบบสเปก Layout

เป็นแผนผังองค์ประกอบแบบแบน พร้อมตัวระบุองค์ประกอบราก:

```json
{
  "root": "page",
  "elements": {
    "page": {
      "type": "Stack",
      "props": { "direction": "vertical", "gap": "md" },
      "children": ["hero", "body"]
    },
    "hero": {
      "type": "ImageHeader",
      "props": { "src": { "$state": "/portrait" }, "title": { "$state": "/name" } },
      "children": []
    },
    "body": {
      "type": "Card",
      "props": {},
      "children": ["stats"]
    },
    "stats": {
      "type": "StatGrid",
      "props": {
        "items": [["Strength", { "$state": "/strength" }], ["Dexterity", { "$state": "/dexterity" }]],
        "cols": 2
      },
      "children": []
    }
  }
}
```

**กฎด้านโครงสร้าง (หากฝ่าฝืน การแสดงผลจะเสียหาย):**

- `root` — คีย์สตริงที่ชี้ไปยังองค์ประกอบราก
- `elements` — แผนผังแบบแบนจากคีย์องค์ประกอบไปยังองค์ประกอบ ห้ามซ้อนองค์ประกอบไว้ภายในกัน ลำดับชั้นระบุผ่าน `children` เท่านั้น
- แต่ละองค์ประกอบมี `type` (ชื่อคอมโพเนนต์), `props` (ออบเจ็กต์), `children` (อาร์เรย์ของคีย์องค์ประกอบ) และอาจมี `visible` (เงื่อนไข อธิบายด้านล่าง)
- ทุกองค์ประกอบ **ต้อง** มีคีย์ `"props": {}` แม้จะไม่มี prop ก็ตาม
- ทุกคีย์ใน `children` **ต้อง** มีอยู่ใน `elements` หากไม่มี child ที่อ้างถึง UI ส่วนนั้นจะไม่แสดง โดยไม่มีข้อความผิดพลาด
- prop แบบ enum ต้องใช้ค่าที่ระบุไว้ **ตรงทุกประการ** `aspectRatio` ใช้ `"ultrawide"`/`"ultratall"` ไม่ใช่ `"ultra-wide"`/`"ultra-tall"`

## การผูกข้อมูล

ฟิลด์เนื้อหาของไฟล์คือสถานะ ใช้ `{ "$state": "/fieldName" }` เพื่อ bind ค่าในตำแหน่งใดก็ตามที่ prop รับค่า:

```json
{ "text": { "$state": "/name" } }
{ "src": { "$state": "/portrait" } }
{ "items": { "$state": "/inventory" } }
```

สำหรับฟิลด์ซ้อนกัน `{ "$state": "/stats/strength" }` จะอ่านค่า
`content.stats.strength`

พาธที่ใช้ได้มาจากฟิลด์ในสคีมาของประเภทไฟล์ รวมถึงชื่อเรียกแทนที่แพลตฟอร์มกำหนดให้ดังต่อไปนี้:

- `/title` — ใช้ค่าเดียวกับ `/name` (ใช้ได้ทั้งสองแบบ)
- `/description` — คำอธิบายของไฟล์
- `/image` — ImageObject หลักของไฟล์ (คอมโพเนนต์ Image/ImageHeader จะจัดการ `.url`, จุดโฟกัส และสถานะการสร้างภาพให้อัตโนมัติ)
- `/createdAt`, `/updatedAt` — เวลาที่สร้างและแก้ไข
- `/_<fieldName>Entries` — สำหรับทุกฟิลด์ชนิด object จะได้ค่า `Object.entries(field)` ในรูปคู่ `[key, value]` ใช้ได้สะดวกกับ `StatGrid`/`Table` เมื่อคีย์ในออบเจ็กต์เปลี่ยนแปลงได้
- ฟิลด์แบบ expression (ค่าคำนวณ) จะถูกคำนวณลงใน state — bind ได้เหมือนฟิลด์อื่น ๆ

## เงื่อนไขการแสดงผล

ใช้ `visible` บนองค์ประกอบเพื่อแสดงหรือซ่อนองค์ประกอบ:

```json
{
  "type": "Image",
  "props": { "src": { "$state": "/portrait" }, "alt": "Portrait" },
  "visible": { "$state": "/portrait" },
  "children": []
}
```

รูปแบบเงื่อนไข:

- ตรวจว่าเป็นค่าจริง (Truthy): `{ "$state": "/field" }`
- ปฏิเสธค่า: `{ "$state": "/field", "not": true }` (เพิ่ม `"not": true` ให้เงื่อนไขใดก็ได้)
- เท่ากับ: `{ "$state": "/field", "eq": "value" }` / `{ "$state": "/field", "neq": "value" }`
- เปรียบเทียบตัวเลข: `{ "$state": "/field", "gt": 5 }` — ใช้ `gte`, `lt`, `lte` ได้เช่นกัน
- ในแต่ละเงื่อนไขใช้ตัวดำเนินการเปรียบเทียบได้เพียงหนึ่งตัว — ห้ามใช้ `eq` ร่วมกับ `gt` เป็นต้น
- AND: `{ "$and": [cond, cond] }` (หรือใช้อาร์เรย์เปล่า ๆ `[cond, cond]`)
- OR: `{ "$or": [cond, cond] }`

ข้อควรทราบสำหรับรูปแบบตรวจค่า truthy เปล่า ๆ: เมื่อพาธ truthy เป็นฟิลด์ที่องค์ประกอบนั้น (หรือ subtree ของมัน) แสดงอยู่ด้วย — เช่นตัวอย่าง Image ด้านบน — ตัวแก้ไขจะคงองค์ประกอบไว้ เพื่อให้ฟิลด์ว่างยังแก้ไขได้ ณ ตำแหน่งเดิม และคอมโพเนนต์จะแสดงสถานะว่างของตัวเองแทน ส่วนเงื่อนไข truthy ที่ตรวจฟิลด์ซึ่ง subtree **ไม่ได้** แสดง (เช่น `{ "$state": "/offersGear" }` ซึ่งใช้ซ่อนส่วนอุปกรณ์ที่แสดง `/gear`) จะซ่อนองค์ประกอบทุกกรณี เช่นเดียวกับเงื่อนไขทั้งหมดที่มีตัวดำเนินการเปรียบเทียบ ใช้รูปแบบอ้างอิงข้ามฟิลด์นี้กับส่วนเสริมที่ถูกควบคุมด้วยสวิตช์

## การแสดงซ้ำตามอาร์เรย์

องค์ประกอบใดก็ได้สามารถแสดง children ซ้ำหนึ่งครั้งต่อสมาชิกแต่ละรายการในฟิลด์อาร์เรย์ โดยใช้ `repeat`:

```json
{
  "trackers-list": {
    "type": "Stack",
    "props": { "direction": "vertical", "gap": "sm" },
    "repeat": { "statePath": "/trackers", "key": "key" },
    "children": ["tracker-row"]
  },
  "tracker-row": {
    "type": "Dots",
    "props": {
      "label": { "$item": "label" },
      "value": { "$item": "current" },
      "max": { "$item": "max" }
    },
    "children": []
  }
}
```

ภายในขอบเขตของ repeat ให้ bind props ด้วย `{ "$item": "field" }` (ฟิลด์ของรายการปัจจุบัน) หรือ `{ "$item": "" }` (รายการปัจจุบันทั้งหมด) ส่วน `visible` รองรับเงื่อนไขที่ใช้ `$item`/`$index` สำหรับแต่ละแถว `key` ระบุชื่อฟิลด์ของรายการที่มีค่าไม่ซ้ำกันและคงที่ ส่วน `repeat.statePath` เป็นพาธสัมบูรณ์ — ไม่รองรับ repeat ซ้อนกัน การแก้ไขค่าแบบ inline บน props ที่ bind ด้วย `$item` จะบันทึกกลับไปยังแถวนั้นในอาร์เรย์ ควรใช้ฟิลด์อาร์เรย์ **หนึ่งฟิลด์** ร่วมกับ `repeat` แทนการแยกเขียนฟิลด์สำหรับแต่ละรายการ

### ตัวติดตามที่แก้ไขได้ซึ่งอิงกับอาร์เรย์คำนวณ (editPath)

นี่คือรูปแบบที่ **แนะนำให้ใช้** สำหรับทรัพยากรของคลาส (เช่น rage, ki และช่องเวท): คำจำกัดความและค่าสูงสุดอยู่ในไฟล์คลาสที่อ้างอิง ส่วนค่าปัจจุบันอยู่ในฟิลด์ map ที่จัดเก็บไว้ในไฟล์นี้ และอาร์เรย์ `resources` ที่คำนวณขึ้นจะนำข้อมูลเหล่านั้นมาจับคู่กัน (ดูรูปแบบ computed-resource-array ในคำแนะนำเรื่อง references-and-computed-fields) ค่าที่คำนวณได้เป็นแบบอ่านอย่างเดียว ดังนั้นคอนโทรลที่แสดงซ้ำบนอาร์เรย์ที่คำนวณจะบันทึกกลับไปยังแถวของอาร์เรย์นั้นไม่ได้ — `props.editPath` จะเปลี่ยนปลายทางที่ prop ซึ่งแก้ไขได้เขียนค่าไป:

```json
{
  "resource-list": {
    "type": "Stack",
    "props": { "direction": "vertical", "gap": "sm" },
    "repeat": { "statePath": "/resources", "key": "key" },
    "children": ["resource-row"]
  },
  "resource-row": {
    "type": "Dots",
    "props": {
      "label": { "$item": "name" },
      "value": { "$item": "current" },
      "max": { "$item": "maximum" },
      "editPath": { "value": "/resourceState/{key}/current" }
    },
    "children": []
  }
}
```

`editPath` จับคู่ชื่อ prop ที่แก้ไขได้กับแม่แบบพาธ state แบบสัมบูรณ์ คอนโทรลยังคงแสดงค่าที่ bind ไว้ (ซึ่งอาจเป็นค่าคำนวณ) แต่การแก้ไขจะถูกบันทึกไปยังพาธแม่แบบที่ resolve แล้ว placeholder `{key}` จะอ่านค่าฟิลด์นั้นจากรายการ repeat ปัจจุบัน ดังนั้นแต่ละแถวที่คำนวณขึ้นมาต้องมีฟิลด์ slug ที่คงที่และตรงกับคีย์ใน map ที่จัดเก็บ ค่าเก็บข้อมูลต้นทางต้องเป็นฟิลด์ map ที่จัดเก็บไว้และใช้ slug คงที่เป็นคีย์ (`resourceState` ในตัวอย่างด้านบน ซึ่งเป็นออบเจ็กต์ที่มี `additionalProperties`) ห้ามใช้ดัชนีแถวหรือชื่อที่แสดงเป็นคีย์

กฎ:

- แม่แบบต้องเป็นพาธ state แบบสัมบูรณ์ ส่วน `{placeholders}` ต้องเป็นชื่อ identifier แอปจะปฏิเสธแม่แบบที่มีรูปแบบผิดเมื่อบันทึก layout ในแอป แต่ `craft push` **ไม่** ตรวจสอบ ให้คัดลอกรูปแบบตามตัวอย่างให้ตรงทุกประการ
- แม่แบบที่มี placeholder จะ resolve ได้เฉพาะภายใน `repeat` เท่านั้น ส่วนแม่แบบที่ไม่มี placeholder ใช้ได้ทุกที่ ค่า placeholder ต้องเป็นสตริงที่ไม่ว่างหรือตัวเลขจำกัด (finite number) ในรายการ repeat หาก resolve ไม่สำเร็จ คอนโทรลจะแสดงเป็นแบบอ่านอย่างเดียว แทนการเขียนค่าผิดตำแหน่ง
- เป้าหมายที่ resolve แล้วต้องเป็นฟิลด์ที่ **จัดเก็บไว้จริง** — หากเป้าหมายอยู่บนหรือลงไปใต้ฟิลด์คำนวณ (expression) ระบบจะปฏิเสธ และคอนโทรลจะคงเป็นแบบอ่านอย่างเดียว
- เป้าหมายไม่จำเป็นต้องมีอยู่ก่อนในเนื้อหาที่จัดเก็บไว้ parent ที่ยังไม่มีจะถูกสร้างเมื่อบันทึกครั้งแรก (เมื่อผู้เล่นคลิกครั้งแรก จะมีค่า `{ "rage": { "current": 2 }` ปรากฏขึ้น)
- รองรับกับ props ที่แก้ไขได้ของ `Dots`, `Stepper`, `Progress`, `TrackBoxes`, `Clock`, `Toggle` และ `Text`

ข้อควรระวัง:

- **ใช้ editPath คู่กับ binding ที่คำนวณค่ากลับมาจากพาธที่เขียนเสมอ** `editPath` ทำให้ prop แก้ไขได้ แม้ค่าที่แสดงจะเป็นค่าคงที่หรือ bind กับฟิลด์อื่น การบันทึกจะสำเร็จ แต่ค่าที่แสดงจะไม่เปลี่ยนตาม อาร์เรย์คำนวณต้องอ่านค่าจากพาธที่จัดเก็บเดียวกันกลับมา (`current: $self.resourceState?.[r.key]?.current ?? 0`)
- **เซกเมนต์ที่มีแต่ตัวเลขจะถูกตีความเป็นดัชนีอาร์เรย์** — `/resourceState/3/current` จะเขียนลงในอาร์เรย์ ไม่ใช่คีย์ของออบเจ็กต์ ใช้คีย์ที่ไม่ใช่ตัวเลขสำหรับการจัดเก็บแบบ map (เช่น `rage`, `slots-1`)

นอก repeat ตัวติดตามเดี่ยวสำหรับทรัพยากรที่ทราบอยู่แล้วไม่จำเป็นต้องใช้ `editPath`: bind `value` ตรงกับพาธที่จัดเก็บ (`{ "$state": "/resourceState/rage/current" }` ซึ่งแก้ไขได้ทันที) และ bind `max` กับฟิลด์ออบเจ็กต์ที่คำนวณแยกตามคีย์ (เช่น `/resourceMaxByName/rage`) — ตัวเชื่อมผ่านออบเจ็กต์ที่คำนวณนี้ยังใช้แสดงค่าสูงสุดและควบคุมการแสดงผลนอก repeat ได้

## คอมโพเนนต์ที่ใช้ได้

Props ที่มี `?` กำกับเป็นตัวเลือก/กำหนดค่าเป็น null ได้ props สำหรับสี (`color`, `bgColor`, `borderColor`, `trackColor`, `labelColor`, `valueColor`) รับค่าสี CSS ได้ทุกแบบ `rounded?` ใช้ค่าใดค่าหนึ่งใน `"none"`/`"sm"`/`"md"`/`"lg"`/`"xl"`/`"2xl"`/`"full"`  
ค่า `aspectRatio` ที่ใช้ได้ทุกแห่ง: `"video"` (16:9), `"square"` (1:1), `"portrait"` (3:4), `"tall"` (9:16), `"ultrawide"` (32:9), `"ultratall"` (9:32)

นอกจากนี้ `Stack`, `Grid` และ `Card` ยังรองรับ `bgImage?` (URL ของภาพพื้นหลัง หรือ binding ไปยังฟิลด์ภาพ) และ `bgImageFit?` — `"cover"` (ค่าเริ่มต้น ครอบภาพให้เต็มพื้นที่), `"contain"` (ปรับภาพให้อยู่ภายในพื้นที่) หรือ `"tile"`/`"tile-x"`/`"tile-y"` (ทำภาพซ้ำในขนาดธรรมชาติเพื่อสร้างพื้นผิวที่ต่อเนื่อง) ใช้ `bgImage` สำหรับภาพประกอบพื้นหลัง คลาส Tailwind ที่ใช้ `url()` ใน `className` ใช้งานไม่ได้ เพราะ stylesheet ถูกคอมไพล์ตอน build

### Layout

| คอมโพเนนต์ | Props | หมายเหตุ |
|-----------|-------|-------|
| `Stack` | `direction?` ("horizontal"/"vertical"), `gap?` ("sm"/"md"/"lg"/"none"), `align?` ("start"/"center"/"end"/"stretch"), `justify?` ("start"/"center"/"end"/"between"/"around"), `wrap?` (bool), `bgColor?`, `bgImage?`, `bgImageFit?`, `rounded?`, `className?` | คอนเทนเนอร์แบบ Flex `className` รับคลาส Tailwind เพิ่มเติม (เช่น `col-span-2`, `mt-4`) |
| `Grid` | `columns?` (1–12), `gap?` ("sm"/"md"/"lg"), `bgColor?`, `bgImage?`, `bgImageFit?`, `rounded?`, `className?` | CSS grid; children อาจใช้ `className: "col-span-*"` |
| `Card` | `title?`, `description?`, `maxWidth?` ("sm"/"md"/"lg"/"full"), `centered?` (bool), `bgColor?`, `borderColor?`, `bgImage?`, `bgImageFit?`, `rounded?`, `className?` | คอนเทนเนอร์แบบการ์ด |
| `Separator` | `orientation?` ("horizontal"/"vertical") | เส้นแบ่ง |
| `Tabs` | `tabs` [{label, value}], `defaultValue?`, `value?`, `bgColor?` | children จะแมปเข้ากับพาเนลตามลำดับ (child แรก = แท็บแรก) |
| `Accordion` | `items` [{title, content}], `type?` ("single"/"multiple") | ส่วนข้อความที่ยุบ/ขยายได้ โดย `content` เป็นสตริง |
| `Collapsible` | `title`, `defaultOpen?` (bool) | พื้นที่ขยาย/ยุบได้ children จะแสดงอยู่ภายใน |
| `Table` | `columns` (string[]), `rows` (string[][]), `caption?` | `rows` เป็นอาร์เรย์สองมิติของสตริงในแต่ละเซลล์ เช่น `[["Alice","admin"],["Bob","user"]]` |

### เนื้อหา

| คอมโพเนนต์ | Props | หมายเหตุ |
|-----------|-------|-------|
| `Heading` | `text`, `level?` ("h1"/"h2"/"h3"/"h4"), `color?` | ค่าเริ่มต้นคือ h2 |
| `Text` | `text`, `variant?` ("caption"/"body"/"muted"/"lead"/"code"), `color?` | ข้อความย่อหน้า |
| `Image` | `src`, `alt?`, `size?` ("sm"/"md"/"lg"/"full"), `align?` ("left"/"center"/"right"), `aspectRatio?` | ต้องระบุ `src` (ให้ bind กับฟิลด์ภาพ) หากต้องการรักษาอัตราส่วนภาพเดิม ให้ละ `aspectRatio` |
| `Badge` | `text`, `variant?` ("default"/"secondary"/"destructive"/"outline"), `color?` | `color` จะใช้แทน variant และปรับสีข้อความให้มีความต่างกับพื้นหลังโดยอัตโนมัติ |
| `Progress` | `value`, `max?`, `label?`, `color?`, `trackColor?`, `showValue?` (bool), `stepper?` (bool) | `showValue` จะแสดง "value / max"; `stepper` เพิ่มปุ่ม −/+ ที่แสดงเมื่อชี้เมาส์ เพื่อเพิ่มหรือลดค่า 1 ใช้แทนการจับคู่แถบความคืบหน้ากับ Stepper แยก สำหรับฟิลด์เดียวกัน |
| `Avatar` | `src?`, `name`, `size?` ("sm"/"md"/"lg") | หากไม่มีภาพ จะใช้ตัวอักษรย่อจาก `name` |
| `Alert` | `title`, `message?`, `type?` ("info"/"success"/"warning"/"error") | กล่องข้อความเน้น |

### คอมโพเนนต์เฉพาะของ Craft

| คอมโพเนนต์ | Props | หมายเหตุ |
|-----------|-------|-------|
| `Markdown` | `content`, `color?` | Markdown ที่จัดรูปแบบสำหรับเนื้อหาร้อยแก้ว ใช้กับฟิลด์ข้อความยาว |
| `StatGrid` | `items` [[label, value], …], `cols?`, `color?`, `bgColor?` | กริดค่าสถานะที่มีป้ายกำกับ แต่ละรายการเป็น tuple [string, string\|number] |
| `DerivedStatGrid` | `items` [[label, base, derived], …], `baseLabel?`, `derivedLabel?`, `cols?`, `color?`, `bgColor?` | จับคู่ค่าพื้นฐานที่แก้ไขได้กับค่าที่คำนวณต่อยอด (เช่น ค่าสถานะความสามารถ + ตัวปรับแต่ง) |
| `BadgeList` | `items` (string[]), `options?` (string[]), `variant?` ("default"/"secondary"/"outline"/"destructive"), `color?`, `fileTypeSlug?`, `fileTypeSlugs?` (string[]), `showAddNew?` (bool), `showAddNewOnHover?` (bool) | ป้ายแบบเรียงต่อกันสำหรับอาร์เรย์สตริง `options` เพิ่มตัวเลือกสำเร็จรูปสำหรับชุดคำศัพท์ที่กำหนดไว้ตายตัว ส่วน `fileTypeSlug` จะเปลี่ยนให้เป็นรายการอ้างอิงแบบกระชับที่แก้ไขได้ (ใช้ `fileTypeSlugs` เมื่อฟิลด์อ้างอิงไฟล์ได้หลายประเภท) ค่าเริ่มต้นของ `showAddNew` และ `showAddNewOnHover` คือ true |
| `Checklist` | `items`, `labelField?`, `checkedField?`, `descriptionField?`, `metaFields?` [{label, field}], `showProgress?` (bool), `emptyText?` | เช็กลิสต์แบบอ่านอย่างเดียวสำหรับอาร์เรย์งาน/วัตถุประสงค์ โดยรายการเป็นสตริงหรือออบเจ็กต์ก็ได้ |
| `Dots` | `value`, `max?`, `label?`, `color?`, `emptyColor?`, `size?` ("sm"/"md"/"lg"), `showValue?` | ตัวติดตามแบบจุดทึบ/โปร่งสำหรับทรัพยากรจำนวนไม่มาก (ช่องเวท, ki, จำนวนครั้งที่ใช้ได้ต่อการพัก) bind `value` กับฟิลด์ตัวเลข — คลิกจุดเพื่อกำหนดค่า `max` มีค่าเริ่มต้น 5 และไม่เกิน 25 |
| `Stepper` | `value`, `label?`, `min?` (default 0), `max?`, `step?`, `showMax?`, `color?`, `size?` | ตัวนับ −/+ สำหรับแก้ไขระหว่างเล่นได้ในแตะเดียว (HP, กระสุน, แต้ม) แต่ละครั้งที่แตะจะบันทึกค่า และคลิกที่ค่าเพื่อพิมพ์ได้ |
| `Toggle` | `value`, `label?`, `variant?` ("switch"/"chip"/"checkbox"), `onLabel?`, `offLabel?`, `color?` | ค่าบูลีนที่สลับได้ในแตะเดียว (แรงบันดาลใจ, สมาธิ, ธงสถานะ) คลิกเพื่อสลับและบันทึก |
| `TrackBoxes` | `boxes?` (default 10), `value?` OR `states?`, `stateOptions?` [{label, symbol}], `groupEvery?`, `label?`, `color?`, `size?`, `showValue?` | แทร็กกล่องสี่เหลี่ยม bind `value` (ตัวเลข) เพื่อระบุจำนวนกล่องที่เติมแล้ว หรือ bind `states` (อาร์เรย์สตริง) เพื่อหมุนเวียนสถานะหลายแบบ (เช่น ความเสียหาย bashing/lethal/aggravated ของ WoD, stress ของ Blades) |
| `ConditionToggles` | `value` (string array), `options?` [strings or {label, value?, color?}], `label?`, `color?` | รายการชิปที่มองเห็นตลอดเวลา คลิกเพื่อสลับการเป็นสมาชิกในอาร์เรย์ที่ bind ไว้ ใช้กับสถานะหรือผลของสถานะ |
| `Clock` | `value`, `segments?` (2–12, default 4), `label?`, `color?`, `emptyColor?`, `size?`, `showValue?` | นาฬิกาความคืบหน้าแบบวงกลมแบ่งส่วน (สไตล์ Blades) สำหรับการนับถอยหลังและนาฬิกาโปรเจกต์ คลิกส่วนเพื่อเติมค่าจนถึงส่วนนั้น |
| `DataTable` | `items` (object array), `columns` [{label, field, type?}], `label?`, `emptyText?` | ตารางที่ bind ข้อมูลได้ พร้อมเซลล์ที่แก้ไขแบบ inline สำหรับอาร์เรย์ข้อมูลที่มีโครงสร้าง (อาวุธ, แถวสิ่งของในคลัง) หากเป็นอาร์เรย์อ้างอิง ให้เลือก `FileReferenceGrid` |
| `FieldList` | `items` [[label, value], …], `labelColor?`, `valueColor?` | รายการป้ายกำกับ/ค่าในแนวตั้ง (ค่าต้องเป็นสตริง) |
| `ImageHeader` | `src` (nullable), `title?`, `subtitle?`, `aspectRatio?` | ภาพหลักพร้อมข้อความซ้อนทับ หากไม่มีภาพจะแสดงพื้นหลังไล่ระดับสีแทน จึงใช้ได้อย่างปลอดภัยโดยไม่ต้องมีเงื่อนไข `visible` ค่าเริ่มต้นของ `aspectRatio` คือ "video" |
| `FormattedDate` | `value`, `format?` ("date"/"relative"/"distance"), `color?` | รูปแบบเช่น "April 29, 2024" / "yesterday" / "2 days ago" |
| `FormattedNumber` | `value`, `style?` ("decimal"/"currency"/"percent"), `currency?`, `color?` | `currency` ใช้รหัส ISO เช่น "USD" |
| `Select` | `value`, `label?`, `placeholder?`, `options?` [{label, value}], `fileTypeSlug?`, `fileTypeSlugs?` (string[]) | เมนูดรอปดาวน์ ใช้ `options` แบบคงที่ หรือใช้ `fileTypeSlug` เพื่อดึงตัวเลือกจากไฟล์ประเภทนั้น (ใช้ `fileTypeSlugs` เมื่อฟิลด์อ้างอิงไฟล์ได้หลายประเภท) |
| `VoiceSelect` | `value`, `label?`, `placeholder?`, `showLabel?` (bool) | ตัวเลือกเสียงสำหรับบทพูดของตัวละคร bind กับฟิลด์สตริงที่มีรูปแบบ "voice" |
| `FileReferenceGrid` | `items`, `fileTypeSlug`, `fileTypeSlugs?` (string[]), `referenceField?`, `columns?`, `size?` ("sm"/"md"/"lg"), `imageAspectRatio?`, `label?`, `metadataFields?`, `emptyState?` (string), `showAddNew?` (bool), `showAddNewOnHover?` (bool), `addNewVariant?` ("inline"/"aside") | การ์ดสำหรับอาร์เรย์ไฟล์อ้างอิง พร้อมตัวเลือกเพิ่ม/นำออกในตัว `fileTypeSlugs` ใช้ระบุประเภทเป้าหมายทั้งหมดของฟิลด์อ้างอิงหลายประเภท ค่าเริ่มต้นของ `emptyState` คือ "None." ค่าเริ่มต้นของ `showAddNew` และ `showAddNewOnHover` คือ true ส่วน `addNewVariant` มีค่าเริ่มต้นเป็น "inline" ขณะที่ "aside" จะแสดงปุ่มแบบกะทัดรัดไว้ข้างป้ายกำกับ ดูรายละเอียดด้านล่าง |
| `TurnTracker` | `combatants`, `stats` [{label, field, maxField?, display?}], `round?`, `currentTurnIndex?`, `fileTypeSlug?`, `pageFieldMapping?`, `conditionsField?`, `notesField?` | ตัวติดตามการเผชิญหน้า `display` ใช้ค่า "bar"/"fraction"/"badges"/"text" |

ห้ามใช้ `PageReferenceGrid` — เป็นชื่อเรียกเดิมที่เลิกใช้แล้วของ `FileReferenceGrid`

## คอมโพเนนต์อ้างอิง

ต้องประกาศพฤติกรรมการอ้างอิงใน **SCHEMA** ก่อน — ฟิลด์ที่จัดเก็บการอ้างอิงต้องมี `referencedFileTypeSlug`:

```json
{
  "armor": { "type": "string", "referencedFileTypeSlug": "armor" },
  "inventory": {
    "type": "array",
    "items": {
      "type": "object",
      "properties": {
        "item": { "type": "string", "referencedFileTypeSlug": "item" },
        "quantity": { "type": "number" }
      }
    }
  }
}
```

คำกำกับในสคีมาคือแหล่งข้อมูลที่เชื่อถือได้ในระยะยาวสำหรับฟิลด์คำนวณ (`load($self.armor)` ใช้ได้เฉพาะกับฟิลด์อ้างอิงที่มีคำกำกับ), backlink และส่วนที่ใช้แก้ไข การใส่คำแนะนำใน layout เพียงอย่างเดียวอาจทำให้ฟิลด์แสดงผลเป็นข้อมูลอ้างอิงได้ แต่ให้จัดสคีมาและ layout ให้สอดคล้องกันเสมอ

ฟิลด์อ้างอิงเดี่ยว → ใช้ `Select` กับ `fileTypeSlug`:

```json
{
  "type": "Select",
  "props": { "value": { "$state": "/armor" }, 
