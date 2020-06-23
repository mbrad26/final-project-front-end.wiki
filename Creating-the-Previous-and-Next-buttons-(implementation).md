
We then implemented them in the TikTokViewer.jsx file like so : 

  render = () => {
    return (
      <div className="tik-tok-viewer" data-cy="tik-tok">
        {this.state.title}
        {this.state.html}
        <button className="previous">Previous</button>
        <button className="next">Next</button>
      </div>
    );
  };
}