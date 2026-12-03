# Android 글자 꺾임 부분의 구멍 현상 조사

조사일: 2026-11-17. 사용자가 보고한 증상은 Android에서 한글과 숫자의 꺾이는 부분이 뚫려 보이며 확대·축소 후에도 남는 현상이다.

## 확인한 내용

- GhostyRoundGhost 지정과 전용 테마를 제거해 기존 Godot 기본 폰트를 복구했다.
- 폰트 교체 이전부터 `gui/theme/default_font_multichannel_signed_distance_field=true`가 설정되어 있었다.
- Godot 4.7.2 Windows headless 검사에서 기본 글꼴은 Open Sans SemiBold, 한글 대체 글꼴은 Malgun Gothic이었다. 두 글꼴 모두 MSDF를 사용하며 소스 크기는 48, pixel range는 16이었다. Android의 실제 대체 글꼴은 이 검사로 확인할 수 없다.
- 코드와 장면에 지정된 외곽선은 최대 8이다. 확인한 기본 MSDF pixel range 16은 공식 문서의 최소 조건인 외곽선 두께의 두 배를 만족한다. 범위 부족을 원인으로 단정할 근거는 없다.

## 유력 원인과 우회 설정

MSDF가 글자 윤곽의 교차·겹침을 처리할 때 생기는 렌더링 결함을 우선 의심한다. 확대해도 같은 꺾임 부분에 남는다는 보고와 부합하지만, 해당 Android 기기에서 재현하거나 GPU 원인을 배제한 것은 아니다. 흰색 자체를 원인으로 확인한 것도 아니다.

Godot 공식 문서는 교차하는 윤곽이 MSDF에서 잘못 렌더링될 수 있다고 설명한다. 관련 엔진 이슈도 같은 한계를 다룬다.

- [Godot 4.7: Using fonts](https://docs.godotengine.org/en/4.7/tutorials/ui/gui_using_fonts.html#msdf-font-rendering)
- [TrueType font rendering artifacts, #96042](https://github.com/godotengine/godot/issues/96042)
- [기본 폰트의 가상 굵게 처리와 MSDF 교차 문제, #61207](https://github.com/godotengine/godot/issues/61207) — 굵게 처리에 관한 사례이므로 일반 Label의 원인을 확정하는 근거는 아니다.

`project.godot`에 Android 전용 `theme/default_font_multichannel_signed_distance_field.android=false`를 추가했다. 같은 기본 폰트를 일반 래스터 방식으로 그리는 우회 조치다. 실제 기기에서 해결 여부를 확인해야 한다. 일반 래스터 방식은 확대 시 선명도와 글자 크기별 캐시 비용이 MSDF와 다를 수 있다.

## 기기에서 확인할 사항

새 Android 빌드를 설치해 문제가 있던 동일 화면·한글·숫자를 기본 배율과 확대 배율에서 비교한다. 기존 APK에는 프로젝트 설정 변경이 반영되지 않는다.

구멍이 사라지면 MSDF 경로가 관련됐다는 근거가 된다. 남으면 기기 모델·Android 버전·GPU, 문제 글자와 화면 캡처를 확보해 GPU 렌더러별 비교로 조사 범위를 넓힌다.

이번 검증은 PC의 기본/대체 글꼴 설정과 Android 전용 설정값 확인까지이며, Android 실기기 렌더링 검증은 포함하지 않는다.
