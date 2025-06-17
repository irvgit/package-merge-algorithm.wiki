# package-merge algorithm
Welcome to the package-merge-algorithm wiki!

# About:
Produces optimal length-limited Huffman code lengths for each element in the sorted range `{p_histogram_first, p_histogram_last}` to each element in the zero-initialized range of integers `{p_result_first, p_result_last}`, where no length is longer than `tp_max_code_length`.

This library is:
- Single header only
- No external dependency
- Lightweight
- Portable
- Tiny and elegant (< 50 loc algorithm impl)
- Entirely constexpr
- Versatile (works generically with ranges)
- Free from any namespace/ADL polution
- Free from any preprocessor, codegen, or hacks.
- Free from any nested errors (everything is strictly restraint)
- Free from any warnings (even with all -Wflags set).

# Example
```cpp
auto frequencies = std::array{5, 10, 15, 20, 500, 1000};
auto lengths     = decltype(frequencies){};
pmg::package_merge<15>(frequencies, lengths);
```

# Documentation
## pmg::package_merge, pmg::package_merge_result
###### Defined in header "package_merge.hpp"

### Call Signature
(1)
```cpp
    template <
        std::ranges::sized_range         tp_sized_range_t,
        std::ranges::random_access_range tp_random_access_range_t,
        typename                         tp_projection_t = std::identity
    >
    requires (
        std::integral<
            std::remove_cvref_t<
                std::invoke_result_t<
                    tp_projection_t,
                    std::ranges::range_value_t<tp_sized_range_t>
                >
            >
        > &&
        std::integral<std::ranges::range_value_t<tp_random_access_range_t>>
    )
    auto constexpr package_merge[[maybe_unused]] (
        tp_sized_range_t&&         p_histogram,
        tp_random_access_range_t&& p_lengths,
        tp_projection_t            p_projection = {}
    )
    const
    -> package_merge_result<
        std::ranges::subrange<
            std::ranges::iterator_t<tp_sized_range_t>,
            std::ranges::sentinel_t<tp_sized_range_t>
        >,
        std::ranges::subrange<
            std::ranges::iterator_t<tp_random_access_range_t>,
            std::ranges::sentinel_t<tp_random_access_range_t>
        >
    >;
```
(2)
```cpp
    template <
        std::input_iterator                                  tp_input_iterator_t,
        std::sentinel_for<tp_input_iterator_t>               tp_sentinel_iterator_t,
        std::input_iterator                                  tp_random_access_iterator_t,
        std::sized_sentinel_for<tp_random_access_iterator_t> tp_sized_sentinel_iterator_t,
        typename                                             tp_projection_t = std::identity
    >
    requires (
        std::integral<
            std::remove_cvref_t<
                std::invoke_result_t<
                    tp_projection_t,
                    std::iter_value_t<tp_input_iterator_t>
                >
            >
        > &&
        std::integral<std::iter_value_t<tp_random_access_iterator_t>>
    )
    auto constexpr package_merge[[maybe_unused]] (
        tp_input_iterator_t          p_histogram_first,
        tp_sentinel_iterator_t&&     p_histogram_last,
        tp_random_access_iterator_t  p_result_first,
        tp_sized_sentinel_iterator_t p_result_last,
        tp_projection_t              p_projection = {}
    )
    const
    -> package_merge_result<
        std::ranges::subrange<
            tp_input_iterator_t,
            tp_sentinel_iterator_t
        >,
        std::ranges::subrange<
            tp_random_access_iterator_t,
            tp_sized_sentinel_iterator_t
        >
    >;
```
### Helper types
(3)
```cpp
    template <
        typename tp_in_t,
        typename tp_out_t
    >
    using package_merge_result = std::ranges::in_out_result<
        tp_in_t,
        tp_out_t
    >;
```
### Parameters
1)   **p_histogram_first, p_histogram_last** - the iterator-sentinel pair defining the histogram range of T

2)   **p_histogram**                         - a sorted range of T

1,2) **p_lengths**                           - a range of integers, of size std::ranges::size(p_histogram) or greater

1,2) **p_projection**                        - an optional projection of which returns an integer when invoked with T

### return value
1,2) a `std::ranges::in_out_result` containing the input range and output range being the following:
- **success**: `{std::ranges::subrange{p_histogram_first, p_histogram_last}, std::ranges::subrange{p_result_first, p_result_last}}`
- **failure**: `{std::ranges::subrange{p_histogram_last, p_histogram_last}, std::ranges::subrange{p_result_last, p_result_last}}`

### template parameters:
1,2) **tp_max_code_length**        - the maximum length limit of the output length values.

1,2) **tp_max_frequency_if_known** - (optional) the maximum input range element value if known at compile time

1,2) **tp_size_if_known**          - (optional) the maximum size of the input range if known at compile time

### Complexity:
O(nL)-time
    
### Notes:
The destination range will yield incorrect results if the input range is not sorted or the destination range is not zero-initialized.


The behavior is undefined if the destination range is not of size `std::ranges::size(p_histogram)` or greater.


`pmg::package_merge` can only fail if `tp_size_if_known` is not specified and the range size exceeds the max max code count for length `tp_max_code_length`.


`pmg::package_merge` has better efficiency when template arguments `tp_max_code_length`, `tp_max_frequency_if_known`, and `tp_size_if_known` are specified, allowing for extra compile-time optimizations.

### Example:
```cpp
auto frequencies = std::array{5, 10, 15, 20, 500, 1000};
auto lengths     = decltype(frequencies){};
pmg::package_merge<15>(frequencies, lengths);
std::println("input frequencies:\n\t{}\noptimal code lengths:\n\t{}", frequencies, lengths);
```

### Output
```
input frequencies:
    {5, 10, 15, 20, 500, 5000}
optimal code lengths:
    {5, 5, 4, 3, 2, 1}
```