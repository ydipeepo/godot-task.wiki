将来決まる値を抽象化するためのクラスです。

> [!TIP]
> このクラスは [`Awaitable`](./awaitable-クラス) の実装です。

<br />

## 目次

**[定数](#定数)**

* [`SKIP`](#skip)

**[メソッド](#メソッド)**

* [`completed`](#completed) <sup>**static**</sup>
* [`canceled`](#canceled) <sup>**static**</sup>
* [`never`](#never) <sup>**static**</sup>
* [`from_v`](#from_v) <sup>**static**</sup>
* [`from`](#from) <sup>**static**</sup>
* [`from_method`](#from_method) <sup>**static**</sup>
* [`from_method_name`](#from_method_name) <sup>**static**</sup>
* [`from_bound_method`](#from_bound_method) <sup>**static**</sup>
* [`from_bound_method_name`](#from_bound_method_name) <sup>**static**</sup>
* [`from_callback`](#from_callback) <sup>**static**</sup>
* [`from_callback_name`](#from_callback_name) <sup>**static**</sup>
* [`from_signal`](#from_signal) <sup>**static**</sup>
* [`from_signal_name`](#from_signal_name) <sup>**static**</sup>
* [`from_conditional_signal`](#from_conditional_signal) <sup>**static**</sup>
* [`from_conditional_signal_name`](#from_conditional_signal_name) <sup>**static**</sup>
* [`defer`](#defer) <sup>**static**</sup>
* [`defer_process_frame`](#defer_process_frame) <sup>**static**</sup>
* [`defer_physics_frame`](#defer_physics_frame) <sup>**static**</sup>
* [`defer_process`](#defer_process) <sup>**static**</sup>
* [`defer_physics`](#defer_physics) <sup>**static**</sup>
* [`delay`](#delay) <sup>**static**</sup>
* [`delay_msec`](#delay_msec) <sup>**static**</sup>
* [`delay_usec`](#delay_usec) <sup>**static**</sup>
* [`all_v`](#all_v) <sup>**static**</sup>
* [`all`](#all) <sup>**static**</sup>
* [`all_count_v`](#all_count_v) <sup>**static**</sup>
* [`all_count`](#all_count) <sup>**static**</sup>
* [`all_settled_v`](#all_settled_v) <sup>**static**</sup>
* [`all_settled`](#all_settled) <sup>**static**</sup>
* [`any_v`](#any_v) <sup>**static**</sup>
* [`any`](#any) <sup>**static**</sup>
* [`any_index_v`](#any_index_v) <sup>**static**</sup>
* [`any_index`](#any_index) <sup>**static**</sup>
* [`race_v`](#race_v) <sup>**static**</sup>
* [`race`](#race) <sup>**static**</sup>
* [`load`](#load) <sup>**static**</sup>
* [`wait_defer`](#wait_defer) <sup>**static**</sup>
* [`wait_defer_process_frame`](#wait_defer_process_frame) <sup>**static**</sup>
* [`wait_defer_physics_frame`](#wait_defer_physics_frame) <sup>**static**</sup>
* [`wait_defer_process`](#wait_defer_process) <sup>**static**</sup>
* [`wait_defer_physics`](#wait_defer_physics) <sup>**static**</sup>
* [`wait_delay`](#wait_delay) <sup>**static**</sup>
* [`wait_delay_msec`](#wait_delay_msec) <sup>**static**</sup>
* [`wait_delay_usec`](#wait_delay_usec) <sup>**static**</sup>
* [`wait_all_v`](#wait_all_v) <sup>**static**</sup>
* [`wait_all`](#wait_all) <sup>**static**</sup>
* [`wait_all_settled_v`](#wait_all_settled_v) <sup>**static**</sup>
* [`wait_all_settled`](#wait_all_settled) <sup>**static**</sup>
* [`wait_any_v`](#wait_any_v) <sup>**static**</sup>
* [`wait_any`](#wait_any) <sup>**static**</sup>
* [`wait_race_v`](#wait_race_v) <sup>**static**</sup>
* [`wait_race`](#wait_race) <sup>**static**</sup>
* [`create_then_v`](#create_then_v) <sup>**static**</sup>
* [`create_then`](#create_then) <sup>**static**</sup>
* [`create_then_method`](#create_then_method) <sup>**static**</sup>
* [`create_then_method_name`](#create_then_method_name) <sup>**static**</sup>
* [`create_then_bound_method`](#create_then_bound_method) <sup>**static**</sup>
* [`create_then_bound_method_name`](#create_then_bound_method_name) <sup>**static**</sup>
* [`create_then_callback`](#create_then_callback) <sup>**static**</sup>
* [`create_then_callback_name`](#create_then_callback_name) <sup>**static**</sup>
* [`create_unwrap`](#create_unwrap) <sup>**static**</sup>
* [`then_v`](#then_v)
* [`then`](#then)
* [`then_method`](#then_method)
* [`then_method_name`](#then_method_name)
* [`then_bound_method`](#then_bound_method)
* [`then_bound_method_name`](#then_bound_method_name)
* [`then_callback`](#then_callback)
* [`then_callback_name`](#then_callback_name)
* [`unwrap`](#unwrap)

<br />

## 定数

`Task` は以下の定数を公開します。

<br />

### `SKIP`
<sup>`: Object`</sup>

> 条件一致を省略するためのプレースホルダです。

> [!TIP]
> この定数は [`from_conditional_signal`](#from_conditional_signal)、[`from_conditional_signal_name`](#from_conditional_signal_name) で使用します。

<br />

## メソッド

`Task` は以下のメソッドを公開します。

<br />

### `completed`
<sup>`(result: Variant = null) -> Task`</sup> <sup>**static**</sup>

完了した `Task` を作成します。

<br />

### `canceled`
<sup>`() -> Task`</sup> <sup>**static**</sup>

キャンセルされた `Task` を作成します。

<br />

### `never`
<sup><code>(cancel: [Cancel](./cancel-クラス) = null) -> Task</code></sup> <sup>**static**</sup>

完了もキャンセルされることもない `Task` を作成します。

> [!TIP]
> この `Task` は `cancel` 引数を指定するか、[`wait`](./awaitable-クラス#wait) に [`Cancel`](./cancel-クラス) を渡さない限りキャンセルされません。

<br />

### `from_v`
<sup><code>(from_init: Variant, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

### `from`
<sup><code>(...from_init: Array) -> Task`</code></sup> <sup>**static**</sup>

`Task` に変換します。

> [!IMPORTANT]
> `from_init` はルールに沿って正規化されます。詳しくは[正規化規則](./正規化規則)をご覧ください。

<br />

### `from_method`
<sup><code>(method: Callable, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

メソッドを `Task` に変換します。

> メソッドの戻り値がこの `Task` の結果になります。

> [!TIP]
> メソッドは以下のシグネチャに一致している必要があります。
>
> - <code>(result: Variant) -> Variant</code>
> - <code>(result: Variant, cancel: [Cancel](./cancel-クラス)) -> Variant</code>

> [!IMPORTANT]
> この `Task` は[デッドロックモニタによる監視](./デッドロックモニタ)の対象です。

<br />

### `from_method_name`
<sup><code>(object: Object, method_name: StringName, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

オブジェクトに定義されているメソッドを `Task` 変換します。

> メソッドの戻り値がこの `Task` の結果になります。

> [!TIP]
> メソッドは以下のシグネチャに一致している必要があります。
>
> - <code>(result: Variant) -> Variant</code>
> - <code>(result: Variant, cancel: [Cancel](./cancel-クラス)) -> Variant</code>

<br />

### `from_bound_method`
<sup><code>(method: Callable, method_args: Array, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

メソッドに引数を束縛し `Task` に変換します。

> [!IMPORTANT]
> この `Task` は[デッドロックモニタによる監視](./デッドロックモニタ)の対象です。

<br />

### `from_bound_method_name`
<sup><code>(object: Object, method_name: StringName, method_args: Array, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

オブジェクトに定義されているメソッドに引数を束縛し `Task` 変換します。

<br />

### `from_callback`
<sup><code>(method: Callback, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

コールバックを `Task` に変換します。

> `resolve` に渡した引数がこの `Task` の結果となります。

> [!TIP]
> コールバックは以下のシグネチャに一致している必要があります。
>
> - <code>(resolve: Callable) -> void</code>
> - <code>(resolve: Callable, reject: Callable) -> void</code>
> - <code>(resolve: Callable, reject: Callable, cancel: [Cancel](./cancel-クラス)) -> void</code>

> [!IMPORTANT]
> この `Task` は[デッドロックモニタによる監視](./デッドロックモニタ)の対象です。

<br />

### `from_callback_name`
<sup><code>(object: Object, method_name: StringName, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

オブジェクトに定義されているコールバックを `Task` に変換します。

> `resolve` に渡した引数がこの `Task` の結果となります。

> [!TIP]
> コールバックは以下のシグネチャに一致している必要があります。
>
> - <code>(resolve: Callable) -> void</code>
> - <code>(resolve: Callable, reject: Callable) -> void</code>
> - <code>(resolve: Callable, reject: Callable, cancel: [Cancel](./cancel-クラス)) -> void</code>

<br />

### `from_signal`
<sup><code>(signal_: Signal, signal_argc := 0, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

シグナルを `Task` に変換します。

> シグナル引数を配列に格納したものがこの `Task` の結果となります。

> [!TIP]
> `signal_argc` にはシグナル引数の数を指定します。

> [!IMPORTANT]
> この `Task` は[デッドロックモニタによる監視](./デッドロックモニタ)の対象です。

<br />

### `from_signal_name`
<sup><code>(object: Object, signal_name: StringName, signal_argc := 0, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

オブジェクトに定義されているシグナルを `Task` に変換します。

> シグナル引数を配列に格納したものがこの `Task` の結果となります。

> [!TIP]
> `signal_argc` にはシグナル引数の数を指定します。

<br />

### `from_conditional_signal`
<sup><code>(signal_: Signal, signal_args := [], cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

シグナルが条件に一致する引数で発火したとき完了する `Task` を作成します。

> 条件に一致したシグナル引数を配列に格納したものがこの `Task` の結果となります。

> [!IMPORTANT]
> この `Task` は[デッドロックモニタによる監視](./デッドロックモニタ)の対象です。

<br />

### `from_conditional_signal_name`
<sup><code>(object: Object, signal_name: StringName, signal_args := [], cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

オブジェクトに定義されているシグナルが条件に一致する引数で発火したとき完了する `Task` を作成します。

> 条件に一致したシグナル引数を配列に格納したものがこの `Task` の結果となります。

<br />

### `defer`
<sup><code>(cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

アイドル状態となるまで待機する `Task` を作成します。

> [!NOTE]
> ここでのアイドル状態とは、プロセス、物理プロセスを抜けた直後、<br />
> すなわち `Node.call_deferred` で遅延した処理が開始されるタイミングを指します。

<br />

### `defer_process_frame`
<sup><code>(cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

次のルートプロセスフレームまで待機する `Task` を作成します。

> `Node.get_process_delta_time` の戻り値がこの `Task` の結果となります。

> [!NOTE]
> ここでのルートプロセスフレームとは、エンジンに設定されている `MainLoop.process_frame` が発火するタイミングを指します。<br />
> [`defer_process`](#defer_process) より優先しますが、フレーム末尾 (`method Node._process` の末尾) まで待機することはできません。<br />

<br />

### `defer_physics_frame`
<sup><code>(cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

次のルート物理フレームまで待機する `Task` を作成します。

> `Node.get_physics_process_delta_time` の戻り値がこの `Task` の結果となります。

> [!NOTE]
> ここでのルート物理フレームとは、エンジンに設定されている `MainLoop.physics_frame` が発火するタイミングを指します。<br />
> [`defer_physics`](#defer_physics) より優先しますが、フレーム末尾 (`Node._physics_process` の末尾) まで待機することはできません。

<br />

### `defer_process`
<sup><code>(cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

次のプロセスフレームまで待機する `Task` を作成します。

> `delta` がこの `Task` の結果となります。

> [!NOTE]
> ここでのプロセスフレームとは、カノニカルの `Node._process` が呼ばれるタイミングを指します。

<br />

### `defer_physics`
<sup><code>(cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

次の物理フレームまで待機する `Task` を作成します。

> `delta` がこの `Task` の結果となります。

> [!NOTE]
> ここでの物理フレームとは、カノニカルの `Node._physics_process` が呼ばれるタイミングを指します。

<br />

### `delay`
<sup><code>(timeout: float, ignore_pause := false, ignore_time_scale := false, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

タイムアウトするまで待機する `Task` を作成します。

> `timeout` がこの `Task` の結果となります。

<br />

### `delay_msec`
<sup><code>(timeout: int, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

タイムアウト (ミリ秒で指定) するまで待機する `Task` を作成します。

> `timeout` を 1,000 で割った値がこの `Task` の結果となります。

<br />

### `delay_usec`
<sup><code>(timeout: int, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

タイムアウト (マイクロ秒) するまで待機する `Task` を作成します。

> `timeout` を 1,000,000 で割った値がこの `Task` の結果となります。

<br />

### `all_v`
<sup><code>(from_inits: Array, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

### `all`
<sup><code>(...from_inits: Array) -> Task`</code></sup> <sup>**static**</sup>

全ての入力が完了するまで待機する `Task` を作成します。

> `from_inits` を配列に格納したものが結果となります。[`Awaitable`](./awaitable-クラス) はアンラップされます。

> [!IMPORTANT]
> <code>from_init**s**</code> はルールに沿って正規化されます。詳しくは[正規化規則](./正規化規則)をご覧ください。

<br />

### `all_count_v`
<sup><code>(from_inits: Array, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

### `all_count`
<sup><code>(...from_inits: Array) -> Task`</code></sup> <sup>**static**</sup>

全ての入力が完了もしくはキャンセルされるまで待機し完了した入力数を返す `Task` を作成します。

> [!IMPORTANT]
> <code>from_init**s**</code> はルールに沿って正規化されます。詳しくは[正規化規則](./正規化規則)をご覧ください。

<br />

### `all_settled_v`
<sup><code>(from_inits: Array, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

### `all_settled`
<sup><code>(...from_inits: Array) -> Task`</code></sup> <sup>**static**</sup>

全ての入力が完了もしくはキャンセルされるまで待機する `Task` を作成します。

> `from_inits` を配列に格納したものが結果となります。リテラルは `Task` にラップされます。

> [!IMPORTANT]
> <code>from_init**s**</code> はルールに沿って正規化されます。詳しくは[正規化規則](./正規化規則)をご覧ください。

<br />

### `any_v`
<sup><code>(from_inits: Array, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

### `any`
<sup><code>(...from_inits: Array) -> Task`</code></sup> <sup>**static**</sup>

入力の内どれかひとつが完了するまで待機する `Task` を作成します。

> `from_inits` の内最初に完了したものが結果となります。[`Awaitable`](./awaitable-クラス) はアンラップされます。

> [!IMPORTANT]
> <code>from_init**s**</code> はルールに沿って正規化されます。詳しくは[正規化規則](./正規化規則)をご覧ください。

<br />

### `any_index_v`
<sup><code>(from_inits: Array, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

### `any_index`
<sup><code>(...from_inits: Array) -> Task`</code></sup> <sup>**static**</sup>

入力の内どれかひとつが完了するまで待機し完了した入力のインデックスを返す `Task` を作成します。

> [!IMPORTANT]
> <code>from_init**s**</code> はルールに沿って正規化されます。詳しくは[正規化規則](./正規化規則)をご覧ください。

<br />

### `race_v`
<sup><code>(from_inits: Array, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

### `race`
<sup><code>(...from_inits: Array) -> Task`</code></sup> <sup>**static**</sup>

入力の内どれかひとつが完了もしくはキャンセルされるまで待機する `Task` を作成します。

> `from_inits` の内最初に完了もしくはキャンセルされたものが結果となります。リテラルは `Task` にラップされます。

> [!IMPORTANT]
> <code>from_init**s**</code> はルールに沿って正規化されます。詳しくは[正規化規則](./正規化規則)をご覧ください。

<br />

### `load`
<sup><code>(resource_path: String, resource_type: String, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

リソースを読み込む `Task` を作成します。

<br />

### `wait_defer`
<sup><code>(cancel: [Cancel](./cancel-クラス) = null) -> Variant`</code></sup> <sup>**static**</sup>

アイドル状態となるまで待機します。

<br />

### `wait_defer_process_frame`
<sup><code>(cancel: [Cancel](./cancel-クラス) = null) -> Variant`</code></sup> <sup>**static**</sup>

次のルートプロセスフレームまで待機します。

<br />

### `wait_defer_physics_frame`
<sup><code>(cancel: [Cancel](./cancel-クラス) = null) -> Variant`</code></sup> <sup>**static**</sup>

次のルート物理フレームまで待機します。

<br />

### `wait_defer_process`
<sup><code>(cancel: [Cancel](./cancel-クラス) = null) -> Variant`</code></sup> <sup>**static**</sup>

次のプロセスフレームまで待機します。

<br />

### `wait_defer_physics`
<sup><code>(cancel: [Cancel](./cancel-クラス) = null) -> Variant`</code></sup> <sup>**static**</sup>

次の物理フレームまで待機します。

<br />

### `wait_delay`
<sup><code>(timeout: float, ignore_pause := false, ignore_time_scale := false, cancel: [Cancel](./cancel-クラス) = null) -> Variant`</code></sup> <sup>**static**</sup>

タイムアウトするまで待機します。

<br />

### `wait_delay_msec`
<sup><code>(timeout: int, cancel: [Cancel](./cancel-クラス) = null) -> Variant`</code></sup> <sup>**static**</sup>

タイムアウト (ミリ秒で指定) するまで待機します。

<br />

### `wait_delay_usec`
<sup><code>(timeout: int, cancel: [Cancel](./cancel-クラス) = null) -> Variant`</code></sup> <sup>**static**</sup>

タイムアウト (マイクロ秒で指定) するまで待機します。

<br />

### `wait_all_v`
<sup><code>(from_inits: Array, cancel: [Cancel](./cancel-クラス) = null) -> Variant`</code></sup> <sup>**static**</sup>

### `wait_all`
<sup><code>(...from_inits: Array) -> Variant`</code></sup> <sup>**static**</sup>

全ての入力が完了するまで待機します。

<br />

### `wait_all_settled_v`
<sup><code>(from_inits: Array, cancel: [Cancel](./cancel-クラス) = null) -> Variant`</code></sup> <sup>**static**</sup>

### `wait_all_settled`
<sup><code>(...from_inits: Array) -> Variant`</code></sup> <sup>**static**</sup>

全ての入力が完了もしくはキャンセルされるまで待機します。

<br />

### `wait_any_v`
<sup><code>(from_inits: Array, cancel: [Cancel](./cancel-クラス) = null) -> Variant`</code></sup> <sup>**static**</sup>

### `wait_any`
<sup><code>(...from_inits: Array) -> Variant`</code></sup> <sup>**static**</sup>

入力の内どれかひとつが完了するまで待機します。

<br />

### `wait_race_v`
<sup><code>(from_inits: Array, cancel: [Cancel](./cancel-クラス) = null) -> Variant`</code></sup> <sup>**static**</sup>

### `wait_race`
<sup><code>(...from_inits: Array) -> Variant`</code></sup> <sup>**static**</sup>

入力の内どれかひとつが完了もしくはキャンセルされるまで待機します。

<br />

### `create_then_v`
<sup><code>(prev: [Awaitable](./awaitable-クラス), then_init: Array, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

### `create_then`
<sup><code>(prev: [Awaitable](./awaitable-クラス), ...then_init: Array) -> Task`</code></sup> <sup>**static**</sup>

結果を受け取り継続させる `Task` を作成します。

<br />

### `create_then_method`
<sup><code>(prev: [Awaitable](./awaitable-クラス), method: Callable, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

結果をメソッドで受け取り継続させる `Task` を作成します。

<br />

### `create_then_method_name`
<sup><code>(prev: [Awaitable](./awaitable-クラス), object: Object, method_name: StringName, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

結果をオブジェクトに定義されているメソッドで受け取り継続させる `Task` を作成します。

<br />

### `create_then_bound_method`
<sup><code>(prev: [Awaitable](./awaitable-クラス), method: Callable, method_args: Array, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

引数を束縛したメソッドで結果を受け取り継続させる `Task` を作成します。

<br />

### `create_then_bound_method_name`
<sup><code>(prev: [Awaitable](./awaitable-クラス), object: Object, method_name: StringName, method_args: Array, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

オブジェクトに定義されている引数を束縛したメソッドで結果を受け取り継続させる `Task` を作成します。

<br />

### `create_then_callback`
<sup><code>(prev: [Awaitable](./awaitable-クラス), method: Callable, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

結果をコールバックで受け取り継続させる `Task` を作成します。

<br />

### `create_then_callback_name`
<sup><code>(prev: [Awaitable](./awaitable-クラス), object: Object, method_name: StringName, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

結果をオブジェクトに定義されているコールバックで受け取り継続させる `Task` を作成します。

<br />

### `create_unwrap`
<sup><code>(prev: [Awaitable](./awaitable-クラス), depth := 1, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup> <sup>**static**</sup>

結果をアンラップする `Task` を作成します。

<br />

### `then_v`
<sup><code>(then_init: Variant, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup>

### `then`
<sup><code>(...then_init: Variant) -> Task`</code></sup>

この `Task` の完了後、結果を受け取り継続させる `Task` を作成します。

> [!IMPORTANT]
> <code>then_init</code> はルールに沿って正規化されます。詳しくは[正規化規則](./正規化規則)をご覧ください。

<br />

### `then_method`
<sup><code>(method: Callable, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup>

この `Task` の完了後、結果をメソッドで受け取り継続させる `Task` を作成します。

> メソッドの戻り値がこの `Task` の結果になります。

> [!TIP]
> メソッドは以下のシグネチャに一致している必要があります。
>
> - <code>(result: Variant) -> Variant</code>
> - <code>(result: Variant, cancel: [Cancel](./cancel-クラス)) -> Variant</code>

> [!IMPORTANT]
> この `Task` は[デッドロックモニタによる監視](./デッドロックモニタ)の対象です。

<br />

### `then_method_name`
<sup><code>(object: Object, method_name: StringName, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup>

この `Task` の完了後、結果をオブジェクトに定義されているメソッドで受け取り継続させる `Task` を作成します。

> メソッドの戻り値がこの `Task` の結果になります。

> [!TIP]
> メソッドは以下のシグネチャに一致している必要があります。
>
> - <code>(result: Variant) -> Variant</code>
> - <code>(result: Variant, cancel: [Cancel](./cancel-クラス)) -> Variant</code>

<br />

### `then_bound_method`
<sup><code>(method: Callable, method_args: Array, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup>

この `Task` の完了後、引数を束縛したメソッドで結果を受け取り継続させる `Task` を作成します。

> [!IMPORTANT]
> この `Task` は[デッドロックモニタによる監視](./デッドロックモニタ)の対象です。

<br />

### `then_bound_method_name`
<sup><code>(object: Object, method_name: StringName, method_args: Array, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup>

この `Task` の完了後、オブジェクトに定義されている引数を束縛したメソッドで結果を受け取り継続させる `Task` を作成します。

<br />

### `then_callback`
<sup><code>(method: Callback, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup>

この `Task` の完了後、結果をコールバックで受け取り継続させる `Task` を作成します。

> `resolve` に渡した引数がこの `Task` の結果となります。

> [!TIP]
> コールバックは以下のシグネチャに一致している必要があります。
>
> - <code>(result: Variant, resolve: Callable) -> void</code>
> - <code>(result: Variant, resolve: Callable, reject: Callable) -> void</code>
> - <code>(result: Variant, resolve: Callable, reject: Callable, cancel: [Cancel](./cancel-クラス)) -> void</code>

> [!IMPORTANT]
> この `Task` は[デッドロックモニタによる監視](./デッドロックモニタ)の対象です。

<br />

### `then_callback_name`
<sup><code>(object: Object, method_name: StringName, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup>

この `Task` の完了後、結果をオブジェクトに定義されているコールバックで受け取り継続させる `Task` を作成します。

> `resolve` に渡した引数がこの `Task` の結果となります。

> [!TIP]
> コールバックは以下のシグネチャに一致している必要があります。
>
> - <code>(result: Variant, resolve: Callable) -> void</code>
> - <code>(result: Variant, resolve: Callable, reject: Callable) -> void</code>
> - <code>(result: Variant, resolve: Callable, reject: Callable, cancel: [Cancel](./cancel-クラス)) -> void</code>

<br />

### `unwrap`
<sup><code>(depth := 1, cancel: [Cancel](./cancel-クラス) = null) -> Task`</code></sup>

この `Task` をアンラップします。

<br />
