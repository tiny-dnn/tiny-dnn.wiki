# data/label format
Tiny-cnn has following interface to train networks.

```cpp
    /**
     * training conv-net
     *
     * @param in                 array of input data
     * @param t                  array of training signals(label or vector)
     * @param epoch              number of training epochs
     * @param on_batch_enumerate callback for each mini-batch enumerate
     * @param on_epoch_enumerate callback for each epoch 
     */
    template <typename OnBatchEnumerate, typename OnEpochEnumerate, typename T>
    void train(const std::vector<vec_t>& in,
               const std::vector<T>&     t,
               size_t                    batch_size,
               int                       epoch,
               OnBatchEnumerate          on_batch_enumerate,
               OnEpochEnumerate          on_epoch_enumerate);
```

"in" is input data, and "t" is training signal. Actual type of T depends on your task.

|task|T|
|---|---|
|classification|label_t (typedef of label_t)|
|regression|vec_t (typedef of std::vector\<double\>)|

```cpp
using namespace tiny_cnn;

void classification() {
    auto mlp = make_mlp<mse, adagrad, tan_h>({2, 10, 2});

    std::vector<vec_t> data = { {0.1, 0.9}, {0.9, 0.1} };
    std::vector<label_t> labels = { 1, 0 };

    mlp.train(data, labels);
}

void regression() {
    auto mlp = make_mlp<mse, adagrad, tan_h>({ 2, 10, 2 });

    std::vector<vec_t> data = { { 0.1, 0.9 }, { 0.9, 0.1 } };
    std::vector<vec_t> target = { { 0.3, 0.2 }, { 1.0, 0.0 } };

    mlp.train(data, target);
}
```

If your input is image data, pixels should be organized by row-wise.

# how to convert my data into these formats?

