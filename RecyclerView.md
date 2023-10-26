# Recycler View 

## RecyclerViewClickListener.java //interface
```
public interface RecyclerViewClickListener {
    void onRecViewItemClick(int position);
}
```

## **RecyclerAdapter.java**
```
public class RecyclerAdapter extends RecyclerView.Adapter<ReclclerAdapter.ViewHolder> {

    private ArrayList<ModelClass> recArrayList = new ArrayList<>();
    //private Context context;
    //for setting up click listener in list item
    private RecyclerViewClickListener recyclerViewClickListener;


    public RecyclerAdapter(RecyclerViewClickListener recyclerViewClickListener) {
        this.recyclerViewClickListener = recyclerViewClickListener;
    }

    public RecyclerAdapter() {
    }

    @NonNull
    @Override
    public ViewHolder onCreateViewHolder(@NonNull ViewGroup parent, int viewType) {
        View view = LayoutInflater.from(parent.getContext()).inflate(R.layout.rec_view_card,parent,false);

        return  new ViewHolder(view);
    }

    @Override
    public void onBindViewHolder(@NonNull ViewHolder holder, int position) {
        
        holder.view.setText(String.valueOf(recArrayList.get(position).getId()));
        

        int index = position;

        //setting click listener
        holder.itemView.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                //passing the clicked position to the interface
                recyclerViewClickListener.onRecViewItemClick(index);
            }
        });

    }

    @Override
    public int getItemCount() {
        return recArrayList.size();
    }

    //getting clicked data
    public ModelClass getItemData(int position) {
        return recArrayList.get(position);
    }



    //updating the data of the recView array
    public void setAdapterData(ArrayList<ModelClass> object) {
        this.recArrayList = object;
        notifyDataSetChanged();
    }

    public static class  ViewHolder extends RecyclerView.ViewHolder{

        private  TextView tv_id;

        public ViewHolder(@NonNull View itemView){
            super(itemView);
            tv_id = itemView.findViewById(R.id.tv_id_coinList);
        }
    }
}
```

## MainActivity.java
```
public class MainActivity extends AppCompatActivity implements RecyclerViewClickListener { //implement to get clicked position
    private RecyclerAdapter recAdapter;
    private RecyclerView recView;
    .
    .
    .
    
    private void setRecViewAdapter() {
        coinRecView = findViewById(R.id.recView_mainActivity);

        RecyclerAdapter = new RecyclerAdapter(this);
        recView.setAdapter(recAdapter);
        recView.setLayoutManager(new LinearLayoutManager(this));
        .
        .
        .
        recAdapter.setAdapterData(new ArrayList<>());
        recAdapter.notifyDataSetChanged();
    }
    
    //implementation of the RecyclerViewClickListener
    //it holds the current clicked position
    @Override
    public void onRecViewItemClick(int position) {
        // Handle item click event
        Coins clickedCoin = coinListAdapter.getItemData(position);
        Toast.makeText(this, "Clicked: " + clickedCoin.getName(), Toast.LENGTH_SHORT).show();

        Intent intent = new Intent(this, CoinDetailsActivity.class);
        intent.putExtra("position",String.valueOf(position+1));
        intent.putExtra("coin_id",clickedCoin.getCoin_id());
        startActivity(intent);
    }
}
```