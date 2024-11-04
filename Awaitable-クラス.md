将来決まる値を抽象化するための共通のインターフェースクラスです。<br />

<br />

## 目次

**[定数](#定数)**

* [`STATE_PENDING`](#state_pending)
* [`STATE_PENDING_WITH_WAITERS`](#state_pending_with_waiters)
* [`STATE_COMPLETED`](#state_completed)
* [`STATE_CANCELED`](#state_canceled)

**[プロパティ](#プロパティ)**

* [`is_completed`](#is_completed)
* [`is_canceled`](#is_canceled)
* [`is_pending`](#is_pending)

**[メソッド](#メソッド)**

* [`get_state`](#get_state) <sup>**virtual**</sup>
* [`wait`](#wait) <sup>**virtual**</sup> <sup>**async**</sup>

**実装例**

**実装のガイドライン**

<br />

## 定数

`Awaitable` は以下の定数を公開します。

<br />

### `STATE_PENDING`
<sup>`: int`</sup>

結果を待機しています。

<br />

### `STATE_PENDING_WITH_WAITERS`
<sup>`: int`</sup>

結果を待機しており、[`wait`](#wait) によりブロックされている呼び出しが一つ以上あります。

<br />

### `STATE_COMPLETED`
<sup>`: int`</sup>

完了しました。

> [!IMPORTANT]
> これ以上状態は変化しません。

<br />

### `STATE_CANCELED`
<sup>`: int`</sup>

キャンセルされました。

> [!IMPORTANT]
> これ以上状態は変化しません。

<br />

## プロパティ

`Awaitable` は以下のプロパティを公開します。

<br />

### `is_completed`
<sup>`: bool`</sup>

この `Awaitable` が完了している場合は `true`、それ以外の場合は `false` を返します。

<br />

### `is_canceled`
<sup>`: bool`</sup>

この `Awaitable` がキャンセルされている場合は `true`、それ以外の場合は `false` を返します。

<br />

### `is_pending`
<sup>`: bool`</sup>

この `Awaitable` が完了もキャンセルもされておらず結果を待機している場合は `true`、それ以外の場合は `false` を返します。

> [!TIP]
> このプロパティの返す値は <code>[get_state](#get_state)() in \[[STATE_PENDING](#state_pending), [STATE_PENDING_WITH_WAITERS](#state_pending_with_waiters)\]</code> と等価です。

<br />

## メソッド

`Awaitable` は以下のメソッドを公開します。

<br />

### `get_state`
<sup><code>() -> int</code></sup> <sup><strong>virtual</strong></sup>

この `Awaitable` の状態を取得します。

> [!NOTE]
> 継承先で実装する必要があります。

<br />

### `wait`
<sup><code>(cancel: [Cancel](./cancel-クラス) = null) -> Variant</code></sup> <sup>**virtual**</sup> <sup>**async**</sup>

この `Awaitable` の結果が決まるまで待機します。

> キャンセルされている場合は `null` を返します。

> [!NOTE]
> 継承先で実装する必要があります。

<br />
