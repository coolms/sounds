# Where every sound comes from

Written by `python3 tools/check.py --write-list` from `sounds.json` and `dist/build.json`; do not edit it by hand.

Every sound in this package is original. Each is calculated from a recipe of notes in `tools/synth.py`, which is
in this package: no recording, no sample, and no ringtone or sound of another product. The script writes the same
bytes every time, so anyone can make the masters again and compare them with the sums below.

## The sounds

| Sound | Origin | Made by | Made from | Licence | sha256 of its master |
|---|---|---|---|---|---|
| `ring` | original | CoolMS | `tools/synth.py: ring()` | MIT | `3f6624d99294a810cf0616ce67fccfeee9d16469d47169e83c0f99abb9f83a91` |
| `message` | original | CoolMS | `tools/synth.py: message()` | MIT | `1492ce7db1e6cdb97ccc427c82fdc7b5f9d622f152d3cf2f9bbb9e569dd8793b` |
| `visitor` | original | CoolMS | `tools/synth.py: visitor()` | MIT | `705e1fdd001ddd3456f78ea27332bcb4c2aa245af3434257ac19c6a1139d69e1` |
| `task` | original | CoolMS | `tools/synth.py: task()` | MIT | `895d12c44f7b7a42ba88f93acc978b96f26dc82b54802c44a6efb867f418953e` |
| `mail` | original | CoolMS | `tools/synth.py: mail()` | MIT | `256eb587d4c72771faf571d7a5577f5e46b90171c482c381eff9a7b9e5ed33cd` |
| `bell` | original | CoolMS | `tools/synth.py: bell()` | MIT | `07e4cb1c551ebaf8cd5b52f77905e636eaaff14f02ac92b24a19d1c4497162d3` |

## The files

Each is its sound's master in another format, with nothing added. In the iOS file of a sound that loops, the
master is repeated.

| File | Sound | Format | sha256 |
|---|---|---|---|
| `dist/web/ring.ogg` | `ring` | opus | `a0b096ca880a510b06915800d3b3d8ef38651e9fde48b1c9d97422a3ece57eaa` |
| `dist/web/ring.m4a` | `ring` | aac | `487eff26e4a4db9e976119bb1980b736717f4aa25f2d525f25896b293da38caa` |
| `dist/android/raw/ring.ogg` | `ring` | vorbis | `7c7c89c5d37c87c8770ebeef2bbe86bdeec85e50eb6db3226d348c93cc93b34d` |
| `dist/ios/ring.caf` | `ring` | adpcm_ima_qt | `40746d43b4b0fbc27a55b61a02bc0c607498d61569fb9b5d7cce337be5fb6eb2` |
| `dist/web/message.ogg` | `message` | opus | `544da2e7636b64449ff69231f7a315c13b75d868df83a69dc674dd9ecb653051` |
| `dist/web/message.m4a` | `message` | aac | `3b31cedb8407f7e38e77008a95d35b1a4fbd3ff2af02999b67ad68be4d1545a1` |
| `dist/android/raw/message.ogg` | `message` | vorbis | `45e3c766f5088be691ab93f7861b51ccee0a33ee59433f649560d3a4fc454fbc` |
| `dist/ios/message.caf` | `message` | adpcm_ima_qt | `ad82cd359ae4fd71a390fe1e256c9cecbdec2f05de31d4078bbdf84f9db7a421` |
| `dist/web/visitor.ogg` | `visitor` | opus | `d7e1ee210cc6af726b7ad682b12f8e14879cf5bd662d703e081bbba89070f71f` |
| `dist/web/visitor.m4a` | `visitor` | aac | `aa7801586462ee519c322a617126fb1e51026543c5216dd2662546a5aa00f65f` |
| `dist/android/raw/visitor.ogg` | `visitor` | vorbis | `3630c80759ec87cb1c4b2b70adcc4569994fa4df5979260a617ac2c754a5dbaf` |
| `dist/ios/visitor.caf` | `visitor` | adpcm_ima_qt | `a8e053f3d1ca2afb29a02c8f1c732991d7e7637f7aeadb72c3d8148b470cbc87` |
| `dist/web/task.ogg` | `task` | opus | `6c3ff8113f849734d6712339ead64ace4f109ea571de71647757e96af5e9c369` |
| `dist/web/task.m4a` | `task` | aac | `981320ec15413f77ab78b8c35aa84f8176b1d3ee96f7d8d7b4d0b336132d4c6e` |
| `dist/android/raw/task.ogg` | `task` | vorbis | `b479891408febaac7f029d5b7fa1bb110eb8d1f5addab35d3100a7acfd112638` |
| `dist/ios/task.caf` | `task` | adpcm_ima_qt | `5ff34f84e8cec891ceccd0eafbb9b413eb71668597847a8e4e5dd8c61039bd25` |
| `dist/web/mail.ogg` | `mail` | opus | `8db13cfcfe56afe5b775e11e4dc42ca521d3b3bc71c33d9c5690181eb6d31680` |
| `dist/web/mail.m4a` | `mail` | aac | `44c5d66a68e5380b784641dd012620677eed0943c7f9169dc7053bf4e06e2c55` |
| `dist/android/raw/mail.ogg` | `mail` | vorbis | `9074872525e0505c5629b6b6dd674caafdbfdb283312bc7318de555d8c855440` |
| `dist/ios/mail.caf` | `mail` | adpcm_ima_qt | `bbeecff83b26d686244f98e7f85996b7c82cd6003b6384b9a91ec3d7125baf50` |
| `dist/web/bell.ogg` | `bell` | opus | `6852b4312104aa010f20245b0b17186cf48c3786390f79c4332d8bb2ad9d435e` |
| `dist/web/bell.m4a` | `bell` | aac | `1550d5f928f244133bccd5372705ee21abcba75ab7d210d121eb42143955c519` |
| `dist/android/raw/bell.ogg` | `bell` | vorbis | `2c75d3693bbdfc9acd334b72b68f10644fc1df88ef316cc3ea7c76655ffe2b1a` |
| `dist/ios/bell.caf` | `bell` | adpcm_ima_qt | `b0ab496eecc02e7d8eb91f4026a1bc82553018036bf07fb3fc124dfd28a50530` |
