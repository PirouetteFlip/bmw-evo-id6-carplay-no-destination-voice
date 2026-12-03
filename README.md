English: [README.en.md](README.en.md)

# BMW EVO ID6 CarPlay 안심주행 안내음 패치

PirouetteFlip · 라이선스 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ko) (출처 표기, 비영리, 같은 라이선스로 재배포)

## 어떤 문제를 해결하나요?

BMW EVO iDrive 6 차량에서 CarPlay 내비를 **목적지 없이(안심주행)** 쓰면 단속카메라 등 음성 안내가 나오지 않습니다. 목적지를 찍으면 소리가 나고, 티맵·네이버지도·애플지도 등 어떤 앱이든 같습니다.

이 패치를 적용하면 **목적지가 없어도 CarPlay 안내음이 나옵니다.** 음악, 전화, 순정 내비는 그대로 정상입니다.

여러 사용자가 각자 차량에 직접 적용하거나 이 방법으로 만든 프로그램을 써서, 문제없이 동작하는 것을 확인했습니다.

## 왜 소리가 안 났나요?

헤드유닛에는 "CarPlay가 길 안내 중일 때만 안내음을 스피커로 보낸다"는 조건이 들어 있습니다. 안심주행은 길 안내 중이 아니라서, 아이폰이 안내음을 보내도 헤드유닛이 스피커로 연결해 주지 않았습니다.

## 어떻게 고치나요?

헤드유닛의 `Connectivity` 파일 안에서 **그 조건 검사 하나만 없앱니다.** 바꾸는 양은 명령어 1개(4바이트)입니다.

- `handleAltAudioUpdate`라는 함수 안에 "길 안내 중이 아니면 건너뛰기"(`beq`) 명령이 있습니다.
- 이 명령을 "아무것도 안 하기"(`NOP`, 바이트 `00 00 a0 e1`)로 바꾸면, 길 안내 여부와 상관없이 안내음이 연결됩니다.

**차량(펌웨어)마다 파일 위치와 바이트 위치가 다릅니다.** 다른 사람의 위치 값을 그대로 쓰지 말고, 본인 차량 파일에서 이 함수와 `beq`를 직접 찾아 바꾸세요. 찾는 방법은 아래 [자세한 내용](#자세한-내용)에 있습니다.

## 적용 전에 알아 둘 것

- 헤드유닛 실행 파일을 바꾸는 작업입니다. **원본 백업을 꼭 만들어 두고**, 정차 상태에서 진행하세요.
- 모든 책임은 본인에게 있습니다.
- 헤드유닛에 SSH로 접속할 수 있어야 합니다. (SSH 여는 방법은 다루지 않습니다.)
- 펌웨어 업데이트나 코딩으로 파일이 바뀌면 패치가 사라지니 다시 적용하면 됩니다.

## 적용 순서 (요약)

1. SSH로 헤드유닛에 접속하고, 본인 차량의 `Connectivity` 파일 위치를 확인합니다. (작성자 차량: `/opt/conn/bin/Connectivity`)

   방법1. 실행 중인 프로그램에서 경로 확인
   ```
   pidin arg | grep -i connectivity
   ```
   방법2. 파일 검색
   ```
   find /opt /fs -name 'Connectivity*' 2>/dev/null
   ```
2. 원본을 꺼내 백업합니다.
   - **USB로**: 차에 꽂은 USB에 복사합니다. (`cp <Connectivity 경로> /fs/usb0/`)
   - **컴퓨터를 차에 연결한 경우**: SSH 파일 전송(WinSCP, FileZilla 같은 SFTP 프로그램이나 `scp`)으로 컴퓨터에 바로 가져옵니다.
3. 파일에서 `handleAltAudioUpdate` 함수 안의 `beq` 명령을 찾아 `00 00 a0 e1`(NOP)로 바꿉니다.
4. 바꾼 파일을 같은 방법(USB 또는 컴퓨터)으로 차에 넣어 교체합니다. 이 파일이 있는 곳은 평소 **읽기 전용**(쓰기 금지)이라 그냥은 바꿀 수 없으니, 아래처럼 잠깐 쓰기를 허용했다가 다시 잠급니다.<br>
   1\) **쓰기 허용**: `mount -uw /fs/sda0`<br>
   2\) **교체**: 원본은 같은 폴더에 `Connectivity.orig`로 이름을 바꿔 남겨 두고, 바꾼 파일을 `Connectivity` 이름으로 넣습니다. 권한은 원본과 같게(`chmod 775`) 맞춥니다.<br>
   3\) **다시 읽기 전용으로**: `mount -ur /fs/sda0`

   `/fs/sda0`은 작성자 차량에서 이 파일이 있는 위치입니다. 실제 명령은 아래 [차에서 바로 바꾸는 법](#자세한-내용)의 4번에 있습니다.
5. 헤드유닛을 재부팅한 뒤, 목적지 없이 CarPlay 내비를 켜고 안내음이 나는지 확인합니다.

## 되돌리기

교체할 때처럼 쓰기를 허용(`mount -uw /fs/sda0`)한 뒤, 같은 폴더의 `Connectivity.orig`를 `Connectivity`로 되돌리고 다시 읽기 전용(`mount -ur /fs/sda0`)으로 바꿉니다. 그다음 재부팅하면 원래대로 돌아갑니다. USB나 컴퓨터에 받아 둔 백업이 마지막 보험입니다.

## 자세한 내용

필요한 분만 펼쳐 보세요.

<details>
<summary><b>원인 분석 (로그로 확인한 내용)</b></summary>

- 목적지를 설정하면 CarPlay 로그에 `Navigation Owner : Apple Device`가 찍히고, 이때만 안내음 경로가 연결됩니다(jacinto 쪽 `sourceID=23 → sinkID=4`).
- 안심주행에서는 `Navigation Owner : None`이고, 이 연결이 한 번도 생기지 않습니다.
- 안심주행에서도 안내음(Alt Audio) 데이터 자체는 헤드유닛까지 옵니다. 스피커로 이어 주는 연결만 없습니다.
- 순정 내비 음성(`sourceID=17 → sinkID=4`)은 항상 연결되므로 영향이 없습니다.
- 이 로그는 CarPlay 연결 라이브러리(`libconn_carplay.so`)가 omap 쪽에 남깁니다. 목적지 있을 때와 없을 때 이 줄을 비교하면 같은 증상인지 확인할 수 있습니다.

</details>

<details>
<summary><b>바꾸는 코드 설명</b></summary>

`handleAltAudioUpdate`는 CarPlay 안내음 상태가 바뀔 때 불리는 함수입니다. 단순화하면 이렇습니다.

```
handleAltAudioUpdate(duckAudio, connectionID):
    로그 출력(bDuckAudio, mConnctionID, CountBuildHighSync, TurnByTurn)
    turnByTurn = CarPlay 길안내 상태      # 안심주행이면 0

    if turnByTurn == 0:                   # cmp r0,#0 ; beq  ← 여기서 건너뜀
        return                            # 안내음 경로를 요청하지 않음 → 소리 없음

    requestBuildHighSyncConnection        # 안내음 경로 요청 (source 23 → sink 4)
```

`cmp r0,#0` 바로 다음의 `beq`를 NOP으로 바꾸면 건너뛰기가 없어져, `requestBuildHighSyncConnection`이 항상 실행됩니다.

</details>

<details>
<summary><b>본인 차량 파일에서 수정할 위치 찾는 법</b></summary>

1. `Connectivity` 파일을 컴퓨터로 가져옵니다. USB에 복사해 옮기거나, 컴퓨터를 차에 연결했다면 SFTP/`scp`로 바로 가져옵니다.
2. 디스어셈블러(Ghidra, IDA 등)로 엽니다. ARM 32비트, 리틀 엔디언입니다. AI에게 파일을 보여 주고 같은 위치를 찾아 달라고 해도 됩니다.
3. 문자열 `handleAltAudioUpdate`(또는 로그 문구 `TurnByTurn`)를 검색하고, 이 문자열을 쓰는 함수로 이동합니다.
4. 그 함수 안에서 길안내 상태 값을 가져온 직후의 `cmp r0, #0` + `beq` 쌍을 찾습니다. `beq`가 건너뛰는 곳 바로 앞(건너뛰지 않으면 실행되는 곳)에 `requestBuildHighSyncConnection` 호출이 있으면 맞습니다.
5. 그 `beq`의 파일 오프셋을 적어 둡니다. `beq` 바이트는 `?? ?? ?? 0a` 형태(마지막이 `0a`)입니다.
6. 그 4바이트를 `00 00 a0 e1`로 바꿉니다. 파일 크기는 그대로여야 합니다.

작성자 차량 예시 (참고용, 본인 차량과 다를 수 있음):

| 항목 | 값 |
| --- | --- |
| 차량 | BMW F33 LCI (한국), EVO iDrive 6, 계기판 6WB |
| 파일 | `/opt/conn/bin/Connectivity` (7,529,956 바이트) |
| 원본 SHA-256 | `17a31d3cabfb4d1d3ae535d85d4e1999ef999d57de3face258401d4396641d5f` |
| `beq` 오프셋 | `0x4FC44C` (`dd bs=4` 기준 블록 1306899) |
| 주변 바이트 | `2c 30 93 e5  33 ff 2f e1  00 00 50 e3  [19 00 00 0a]  24 30 94 e5` |
| 패치 후 | `[19 00 00 0a]` → `00 00 a0 e1` |

</details>

<details>
<summary><b>컴퓨터 없이 차에서 바로 바꾸는 법 (SSH 명령)</b></summary>

오프셋을 이미 알고 있을 때 쓰는 방법입니다. 작성자는 안드로이드 폰 터미널 앱으로 이렇게 했습니다. 차 쉘에는 `hexdump`, `xxd`, `python` 등이 없어서 `dd`, `sed -n l`, ksh 내장 `print`만 씁니다.

아래 `FILE`은 본인 차량의 `Connectivity` 경로, `N`은 `beq` 오프셋 ÷ 4 입니다. `/fs/sda0`은 작성자 차량에서 그 파일이 있는 파티션입니다(기본 읽기 전용).

```
# 0. 위치 확인: beq는 마지막 바이트가 0a라 출력이 두 줄로 나뉘어 보입니다
dd if=FILE bs=4 skip=N count=1 | sed -n l

# 1. USB 백업
cp FILE /fs/usb0/t_Connectivity.orig

# 2. NOP 4바이트 만들기 (/dev/shmem은 RAM)
(dd if=/dev/zero bs=1 count=2 2>/dev/null; print -n '\0240\0341') > /dev/shmem/t_nop

# 3. RAM에서 복사본 패치 후 확인 (크기 그대로, 출력 \000\000\240\341$)
cp FILE /dev/shmem/t_Conn_patched
dd if=/dev/shmem/t_nop of=/dev/shmem/t_Conn_patched bs=4 seek=N conv=notrunc
ls -l FILE /dev/shmem/t_Conn_patched
dd if=/dev/shmem/t_Conn_patched bs=4 skip=N count=1 | sed -n l

# 4. 교체 (원본은 .orig로 남김)
mount -uw /fs/sda0
cp /dev/shmem/t_Conn_patched FILE.new && chmod 775 FILE.new
mv FILE FILE.orig && mv FILE.new FILE
mount -ur /fs/sda0

# 5. 재부팅
```

되돌리기:

```
mount -uw /fs/sda0
cp FILE.orig FILE.rst && mv FILE.rst FILE
mount -ur /fs/sda0
```

- `Connectivity`는 죽어도 자동 재시작되지 않으므로(`MaxProcessRestarts=0`) 재부팅으로 적용합니다.
- 차에 `chown`이 없어 파일 소유자가 root로 바뀌지만, 문제는 없었습니다.
- 로그 확인: 안내음이 난 직후 10초 안에 `on -f hu-jacinto sloginfo | grep "sourceID=23"`

</details>

<details>
<summary><b>효과 없었던 다른 방법</b></summary>

- `carplay.ini`의 `NativeNaviSupported=NO`: 변화 없음
- `carplay.ini`의 AltAudio 줄 삭제: CarPlay 소리 자체가 망가짐 (원복)

</details>

## 수정 이력

| 날짜 | 내용 |
| --- | --- |
| 2026-11-25 | 1차 작성. BMW F33 LCI 한 대에서 검증 |
| 2026-11-30 | 여러 사용자 적용 결과 반영. 차량마다 다른 위치를 직접 찾는 방식으로 정리하고, 쉬운 설명과 자세한 내용을 나눔 |
